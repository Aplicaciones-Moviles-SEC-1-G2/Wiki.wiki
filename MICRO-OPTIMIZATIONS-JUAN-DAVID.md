# MICRO-OPTIMIZATIONS [JUAN DAVID]

---

## DEFINITION OF SCENARIOS

### Scenarios — ParkingStats Feature

**Scenario 1 — First open with network connection**
The user opens the app, navigates to Profile, and taps "My Parking Stats" for the first time. The LRU cache is cold and DataStore has no previous sync. The app fetches all vehicleRecords from Firestore, computes the stats across the 3 coroutines, saves to DataStore + JSON file, populates the LRU, and renders the full dashboard with KPI cards, insights, and the bar chart.

**Scenario 2 — Repeat open within cache TTL (1 hour)**
The user navigates back to Profile and reopens "My Parking Stats" within the same session (less than 1 hour after the first open). The LRU cache has a valid hit. The stats are shown instantly from memory without any Firestore call or disk read.

**Scenario 3 — Cold start after app restart (network available)**
The user force-closes the app and reopens it. The LRU cache is cleared. DataStore has a valid timestamp (less than 1 hour old) and the JSON file exists. The app reads the metadata from DataStore and the stats from the JSON file, shows the data immediately, and populates the LRU for the session.

**Scenario 4 — Open in airplane mode with cached data**
The user activates airplane mode and opens "My Parking Stats". The LRU is cold (new session) but the JSON file exists from a previous session. The OfflineBanner is shown. Stats are served from the JSON file. No Firestore call is attempted — `withTimeoutOrNull(5_000L)` catches the timeout and the catch block serves the file.

**Scenario 5 — Open in airplane mode with no cached data**
The user opens "My Parking Stats" for the very first time with no network connection. LRU, DataStore, and JSON file are all empty. After 5 seconds the Firestore timeout fires, the catch block finds no file, and the error state is displayed.

---

### Scenarios — CostBreakdown Feature

**Scenario 1 — First open with network connection**
The user opens the app, navigates to Profile, and taps "Cost Breakdown" for the first time. The LRU cache is cold. The app fetches all vehicleRecords from Firestore, computes costs across the 3 coroutines (all-time spent, avg per session, daily cap %, monthly spending, avg cost by day), stores the result in the LRU cache, and renders the full breakdown with KPI cards, the monthly bar, and the weekly cost chart.

**Scenario 2 — Repeat open within cache TTL (30 minutes)**
The user navigates back to Profile and reopens "Cost Breakdown" within 30 minutes. The LRU cache has a valid hit. The breakdown is shown instantly from memory. No Firestore call or computation is made.

**Scenario 3 — Repeat open after cache expiry (more than 30 minutes)**
The user reopens "Cost Breakdown" after more than 30 minutes. The LRU entry is found but its TTL has expired — `CostBreakdownCache.get()` removes it and returns null. The app goes back to Firestore, recomputes, updates the LRU, and re-renders the UI with fresh data.

**Scenario 4 — Open in airplane mode with cached data**
The user activates airplane mode and opens "Cost Breakdown". If the LRU still has a valid entry (within 30 min TTL), the data appears instantly from memory and the OfflineBanner is shown. If the LRU is cold, `withTimeoutOrNull(5_000L)` catches the Firestore timeout after 5 seconds and the error state is shown with the OfflineBanner.

**Scenario 5 — Open in airplane mode with no cached data**
The user opens "Cost Breakdown" for the first time with no network. LRU is empty. After 5 seconds the timeout fires and the error state is displayed with the OfflineBanner.

---

## MICRO-OPTIMIZATION ANALYSIS AND IMPLEMENTATION

### Stage 1: Analysis

---

#### ParkingStats Feature

##### Scenario 1

### Pre-Optimization Analysis — Live Telemetry

<img width="1754" height="850" alt="image" src="https://github.com/user-attachments/assets/65a26916-d7f1-466a-86f3-cb28134a1cb0" />

**CPU:**

- High spikes at startup (0:00–0:15) during app initialization — reaching close to 100%
- Sustained activity from `art_parking_app` and `RenderThread` throughout the entire session
- `DefaultDispatcher` threads appear active around 1:15–1:30, corresponding to the moment stats are computed on `Dispatchers.Default`
- Main thread shows constant work — signal that some operations could be moved off the Main thread
- Thread count reaches **104 threads** — high number for an app of this size

**Memory:**

- Stable usage between **40–50 MB** during normal navigation
- Notable jump around **1:15** (approaching 256 MB) — coincides with ParkingStats opening and Firestore fetch + computation
- GC events (trash icons) appear frequently between **1:00 and 1:30** — the Garbage Collector is running repeatedly, indicating unnecessary allocations during stats loading

**Issues identified:**

- **Frequent GC between 1:00–1:30** → unnecessary allocations when building stats objects
- **High thread count (104)** → possible uncancelled coroutines or threads
- **Memory spike on ParkingStats open** → intermediate objects created during Firestore document parsing

---

##### Scenario 2

### Analysis — Scenario 2 — ParkingStats, repeat open within cache TTL (LRU Hit)

<img width="1756" height="852" alt="image" src="https://github.com/user-attachments/assets/6b38d6de-7e5c-4222-85ea-66c90006bb9d" />

**CPU:**

- Thread count at **87 threads** — lower than Scenario 1 (94) confirming that no new IO or Default coroutines are spawned when the LRU serves the data
- `DefaultDispatcher` threads show only **2 minimal spikes** around 0:30 — these correspond to the first load before the LRU was warm, not to subsequent cache hits
- After 0:45 the `DefaultDispatcher` is completely idle — the 2nd and 3rd ParkingStats openings served entirely from LRU with zero computation
- CPU activity is predominantly gray (system/other processes) with very little green (app) — the app itself is barely consuming CPU on repeat opens

**Memory:**

- Notable **memory drop at ~0:45** — this is `onCleared()` firing when navigating away, releasing the LRU timestamps and cache entries as expected from Optimization #12
- Only **1 GC event** visible at ~0:45, coinciding with the memory release — far fewer than Scenario 1
- Memory stays flat and stable after the drop — no allocations from Firestore parsing or computation

**Key finding:** The LRU Cache is working exactly as designed. Repeat opens within the TTL window cost essentially zero CPU and generate no GC pressure. The `DefaultDispatcher` threads are completely idle on cache hits, confirming that Optimizations #1, #4, and #5 are only relevant for the first load path — the cache hit path is already optimal.

**No additional optimizations needed for Scenario 2** — the behavior is already at its best possible state.

---

##### Scenario 3

### Analysis — Scenario 3 — Cold Start After App Restart (ParkingStats + CostBreakdown)

<img width="1754" height="857" alt="image" src="https://github.com/user-attachments/assets/efa550ae-fa91-406d-8e5d-56b17168d18c" />

**CPU:**

- Thread count at **91 threads** — higher than Scenario 2 (87–88) but lower than Scenario 1 (94), which makes sense: the LRU is cold so DataStore and JSON file reads happen on `Dispatchers.IO`, but no Firestore call or `Dispatchers.Default` computation is triggered
- `art_parking_app` shows activity at startup and around 0:45 during screen navigations — these are the DataStore reads and JSON file reads on IO
- `AsyncTask` and `ConnectivityThr` threads visible — these are the NetworkMonitor threads from the OfflineBanner system registering connectivity callbacks
- No `DefaultDispatcher` threads visible — confirms that the JSON fallback path serves data without triggering any CPU-intensive computation
- CPU stays consistently below 50% after the initial startup spike at 0:00

**Memory:**

- Memory starts at approximately **192 MB** at cold start — higher than warm start because all app libraries and Firebase SDKs are being loaded fresh
- Gradual increase from ~192 MB to ~224 MB between 0:00 and 0:30 as Firebase, Coil and Compose initialize
- **Memory drop at ~0:45** — same `onCleared()` pattern seen in Scenario 2, confirming lifecycle cleanup is working on cold start too
- Only **1 GC event** at ~0:45 — no GC pressure during the JSON file reads for ParkingStats or CostBreakdown
- Memory breakdown visible: Java 23.3 MB, Native 29.1 MB, Code 36.9 MB, Others 127.6 MB

**Comparison — All Scenarios So Far**

| **Metric** | **Scenario 1 (Firestore)** | **Scenario 2 (LRU Hit)** | **Scenario 3 (Cold + JSON)** |
|---|---|---|---|
| Thread count | 94 | 87–88 | 91 |
| GC events | 2 | 1 | 1 |
| DefaultDispatcher | Active | Idle | Idle |
| Memory behavior | Spike then stable | Stable + drop | Gradual rise + drop |
| Data source | Firestore | LRU Cache | DataStore + JSON |

**No additional optimizations needed for Scenario 3** — the JSON fallback path is efficient. The IO reads are fast and generate no GC pressure.

---

##### Scenario 4

### Analysis — Scenario 4 — Open in Airplane Mode with Cached Data (ParkingStats + CostBreakdown)

<img width="1756" height="855" alt="image" src="https://github.com/user-attachments/assets/4240a872-1e2e-4c5b-b621-10e42f40b809" />

**CPU:**

- Thread count at **93 threads** — slightly higher than Scenario 2 (87–88) but lower than Scenario 1 (94). The extra threads come from `ConnectivityThr` and `AsyncTask` — the NetworkMonitor actively polling for connectivity changes while in airplane mode
- `art_parking_app` shows more frequent activity than Scenario 2 — this is the `withTimeoutOrNull(5_000L)` timeout firing on the Firestore call, then the catch block serving the cached data
- `ConnectivityThr` thread is continuously active throughout the entire session — confirming the NetworkMonitor is running and detecting the offline state to show the OfflineBanner
- No `DefaultDispatcher` threads visible — no computation triggered since cached data is served directly
- CPU stays below 50% after the initial startup, with periodic small spikes corresponding to each screen open

**Memory:**

- Memory rises gradually from ~80 MB to ~230 MB between 0:00 and 0:45 — higher than Scenario 2 because the 5-second Firestore timeout keeps a pending coroutine alive before falling back to cache
- **Notable memory drop at ~1:00** — the largest drop seen across all scenarios, likely the combined effect of `onCleared()` plus the timeout coroutine being cancelled and garbage collected
- Only **1 GC event** at ~1:00 — despite the timeout mechanism, GC pressure remains low

**Comparison — All Scenarios**

| **Metric** | **S1 Firestore** | **S2 LRU Hit** | **S3 Cold+JSON** | **S4 Offline+Cache** |
|---|---|---|---|---|
| Thread count | 94 | 87–88 | 91 | 93 |
| GC events | 2 | 1 | 1 | 1 |
| DefaultDispatcher | Active | Idle | Idle | Idle |
| ConnectivityThr | Absent | Absent | Present | Continuously active |
| Memory peak | ~224 MB | Stable | ~224 MB | ~230 MB |

**No additional optimizations needed for Scenario 4** — the offline+cache path is efficient. The only overhead is the 5-second Firestore timeout which is intentional and necessary.

---

##### Scenario 5

### Analysis — Scenario 5 — Open in Airplane Mode with No Cached Data (ParkingStats + CostBreakdown)

<img width="1756" height="848" alt="image" src="https://github.com/user-attachments/assets/279f23e9-9a4d-49a2-8ff3-13aef4af6415" />

**CPU:**

- Thread count at **88 threads** — surprisingly low given this is the worst-case scenario. This is because without cached data, the app launches the Firestore coroutine on `Dispatchers.IO` but immediately hits the `withTimeoutOrNull(5_000L)` wall — no computation on `Dispatchers.Default` is ever triggered since there are no records to process
- `art_parking_app` shows activity in two clear clusters: around 0:10–0:15 (ParkingStats timeout) and around 1:00–1:05 (CostBreakdown timeout) — each cluster represents exactly 5 seconds of waiting for Firestore to respond before giving up
- `ConnectivityThr` is continuously active — the NetworkMonitor is running and correctly showing the OfflineBanner on both screens
- App CPU usage at **25%** — higher than other scenarios because the timeout coroutine is actively waiting on the IO thread pool for 5 seconds per screen

**Memory:**

- Memory starts at ~192 MB and rises to ~220 MB during Profile loading
- **Sharp drop at ~0:15** — this is the first `withTimeoutOrNull` firing for ParkingStats, the coroutine is cancelled and GC runs immediately
- Memory stays flat between 0:15 and 1:00 — no allocations during the idle period between screens
- Only **1 GC event** at ~0:15 — the timeout mechanism is clean and releases memory promptly

**Comparison — All 5 Scenarios**

| **Metric** | **S1 Firestore** | **S2 LRU Hit** | **S3 Cold+JSON** | **S4 Offline+Cache** | **S5 Offline+NoCache** |
|---|---|---|---|---|---|
| Thread count | 94 | 87–88 | 91 | 93 | 88 |
| GC events | 2 | 1 | 1 | 1 | 1 |
| DefaultDispatcher | Active | Idle | Idle | Idle | Idle |
| App CPU % | Low | Low | Low | Low | 25% |
| Memory peak | ~224 MB | Stable | ~224 MB | ~230 MB | ~220 MB |
| Data source | Firestore | LRU | DataStore+JSON | LRU/JSON | Error state |

**No additional optimizations needed for Scenario 5** — the timeout mechanism works correctly and the error state is shown cleanly without crashing or leaking memory. The 25% App CPU is expected and unavoidable — it represents the coroutine waiting on the IO thread during the 5-second timeout.

---

#### CostBreakdown Feature

##### Scenario 1

### Pre-Optimization Analysis — Live Telemetry

<img width="1757" height="853" alt="image" src="https://github.com/user-attachments/assets/f4148650-b3b9-4f75-8bea-b17ae2269471" />

**CPU:**

- High spikes at startup (0:00–0:15) during app initialization — reaching close to 100%, consistent with the ParkingStats recording
- Sustained `art_parking_app` and `RenderThread` activity throughout the session
- `DefaultDispatcher` threads activate around 1:00–1:15, corresponding to the cost calculations running on `Dispatchers.Default` (`groupBy`, `sumOf`, `average`, `sortedByDescending`)
- Thread count reaches **110 threads** — slightly higher than ParkingStats (104), likely due to the additional Coil ImageLoader threads being initialized alongside the LRU cache operations
- CPU activity after 1:15 remains moderate and stable, indicating the LRU cache is serving subsequent requests without triggering new computation

**Memory:**

- Stable usage between **40–50 MB** during normal navigation
- Notable jump around **1:00–1:10** — coincides with CostBreakdown opening, Firestore fetch, and the cost computation pipeline
- Memory stabilizes after the jump and remains elevated at approximately **50–60 MB** for the rest of the session, suggesting some objects from the computation are being retained in the LRU cache as expected
- GC events (trash icons) cluster between **1:00 and 1:20** — Garbage Collector running repeatedly during the Firestore document parsing and stats computation, indicating short-lived intermediate objects being created and discarded

**Issues identified:**

- **Frequent GC between 1:00–1:20** → unnecessary short-lived allocations during Firestore document parsing and cost computation
- **Thread count higher than ParkingStats (110 vs 104)** → Coil ImageLoader initialization adds extra threads even when no image is actively being loaded
- **CPU spike on CostBreakdown open** → `sortedByDescending` on the `avgCostByDay` map creates a new list on every load, even when the data has not changed
- **Memory remains elevated after load** → the Coil ImageLoader instance held in the ViewModel retains memory even when the screen is not active

---

##### Scenario 2

### Analysis — Scenario 2 — CostBreakdown, repeat open within cache TTL (LRU Hit)

<img width="1754" height="847" alt="image" src="https://github.com/user-attachments/assets/49538099-889c-470a-8368-c217d54db00c" />

**CPU:**

- Thread count at **88 threads** — lower than Scenario 1 (94) and consistent with ParkingStats Scenario 2 (87), confirming that no new IO or Default coroutines are launched on cache hits
- `art_parking_app` and `RenderThread` show periodic activity corresponding to UI rendering on each screen open, but the bursts are short and isolated
- `.googleapis.com` thread appears briefly at startup — this is the initial Firestore connection being established, not related to CostBreakdown data loading
- `DefaultDispatcher` threads are completely absent from the visible thread list — confirming that cost calculations on `Dispatchers.Default` are not triggered when the LRU serves the data
- CPU stays predominantly below 50% after the initial startup spike

**Memory:**

- Memory curve is **extremely stable** throughout the entire session — no spikes at any of the 3 CostBreakdown openings
- Only **1 GC event** at ~0:45, which is the same pattern seen in ParkingStats Scenario 2 — triggered by normal background GC, not by CostBreakdown activity
- Memory actually **decreases slightly** around 0:45 — consistent with `onCleared()` releasing the LRU cache entry when navigating away, confirming Optimization #12 is working

**Comparison — Scenario 2: ParkingStats vs CostBreakdown**

| **Metric** | **ParkingStats** | **CostBreakdown** |
|---|---|---|
| Thread count | 87 | 88 |
| GC events | 1 | 1 |
| DefaultDispatcher activity | Minimal | None |
| Memory behavior | Drop at ~0:45 | Stable then slight drop |

Both features behave identically on repeat opens — the LRU cache eliminates all Firestore calls and computation, resulting in near-zero CPU and GC impact.

**No additional optimizations needed for CostBreakdown Scenario 2** — behavior is already optimal.

---

##### Scenario 3

### Analysis — Scenario 3 — Cold Start After App Restart (ParkingStats + CostBreakdown)

<img width="1754" height="855" alt="image" src="https://github.com/user-attachments/assets/f025b6f6-d371-44db-9925-079fa452f0e2" />

**CPU:**

- Thread count at **91 threads** — higher than Scenario 2 (87–88) but lower than Scenario 1 (94), which makes sense: the LRU is cold so DataStore and JSON file reads happen on `Dispatchers.IO`, but no Firestore call or `Dispatchers.Default` computation is triggered
- `art_parking_app` shows activity at startup and around 0:45 during screen navigations — these are the DataStore reads and JSON file reads on IO
- `AsyncTask` and `ConnectivityThr` threads visible — these are the NetworkMonitor threads from the OfflineBanner system registering connectivity callbacks
- No `DefaultDispatcher` threads visible — confirms that the JSON fallback path serves data without triggering any CPU-intensive computation
- CPU stays consistently below 50% after the initial startup spike at 0:00

**Memory:**

- Memory starts at approximately **192 MB** at cold start — higher than warm start because all app libraries and Firebase SDKs are being loaded fresh
- Gradual increase from ~192 MB to ~224 MB between 0:00 and 0:30 as Firebase, Coil and Compose initialize
- **Memory drop at ~0:45** — same `onCleared()` pattern seen in Scenario 2, confirming lifecycle cleanup is working on cold start too
- Only **1 GC event** at ~0:45 — no GC pressure during the JSON file reads for ParkingStats or CostBreakdown
- Memory breakdown visible: Java 23.3 MB, Native 29.1 MB, Code 36.9 MB, Others 127.6 MB

**Comparison — All Scenarios So Far**

| **Metric** | **Scenario 1 (Firestore)** | **Scenario 2 (LRU Hit)** | **Scenario 3 (Cold + JSON)** |
|---|---|---|---|
| Thread count | 94 | 87–88 | 91 |
| GC events | 2 | 1 | 1 |
| DefaultDispatcher | Active | Idle | Idle |
| Memory behavior | Spike then stable | Stable + drop | Gradual rise + drop |
| Data source | Firestore | LRU Cache | DataStore + JSON |

**No additional optimizations needed for Scenario 3** — the JSON fallback path is efficient. The IO reads are fast and generate no GC pressure.

---

##### Scenario 4

### Analysis — Scenario 4 — Open in Airplane Mode with Cached Data (ParkingStats + CostBreakdown)

<img width="1755" height="858" alt="image" src="https://github.com/user-attachments/assets/27daa2b9-c934-4bb7-bef1-9e7a620c6681" />

**CPU:**

- Thread count at **93 threads** — slightly higher than Scenario 2 (87–88) but lower than Scenario 1 (94). The extra threads come from `ConnectivityThr` and `AsyncTask` — the NetworkMonitor actively polling for connectivity changes while in airplane mode
- `art_parking_app` shows more frequent activity than Scenario 2 — this is the `withTimeoutOrNull(5_000L)` timeout firing on the Firestore call, then the catch block serving the cached data
- `ConnectivityThr` thread is continuously active throughout the entire session — confirming the NetworkMonitor is running and detecting the offline state to show the OfflineBanner
- No `DefaultDispatcher` threads visible — no computation triggered since cached data is served directly
- CPU stays below 50% after the initial startup, with periodic small spikes corresponding to each screen open

**Memory:**

- Memory rises gradually from ~80 MB to ~230 MB between 0:00 and 0:45 — higher than Scenario 2 because the 5-second Firestore timeout keeps a pending coroutine alive before falling back to cache
- **Notable memory drop at ~1:00** — the largest drop seen across all scenarios, likely the combined effect of `onCleared()` plus the timeout coroutine being cancelled and garbage collected
- Only **1 GC event** at ~1:00 — despite the timeout mechanism, GC pressure remains low

**Comparison — All Scenarios**

| **Metric** | **S1 Firestore** | **S2 LRU Hit** | **S3 Cold+JSON** | **S4 Offline+Cache** |
|---|---|---|---|---|
| Thread count | 94 | 87–88 | 91 | 93 |
| GC events | 2 | 1 | 1 | 1 |
| DefaultDispatcher | Active | Idle | Idle | Idle |
| ConnectivityThr | Absent | Absent | Present | Continuously active |
| Memory peak | ~224 MB | Stable | ~224 MB | ~230 MB |

**No additional optimizations needed for Scenario 4** — the offline+cache path is efficient. The only overhead is the 5-second Firestore timeout which is intentional and necessary.

---

##### Scenario 5

### Analysis — Scenario 5 — Open in Airplane Mode with No Cached Data (ParkingStats + CostBreakdown)

<img width="1753" height="848" alt="image" src="https://github.com/user-attachments/assets/cf1fc7ec-336d-418d-be7e-4e7095ddc701" />

**CPU:**

- Thread count at **88 threads** — surprisingly low given this is the worst-case scenario. This is because without cached data, the app launches the Firestore coroutine on `Dispatchers.IO` but immediately hits the `withTimeoutOrNull(5_000L)` wall — no computation on `Dispatchers.Default` is ever triggered since there are no records to process
- `art_parking_app` shows activity in two clear clusters: around 0:10–0:15 (ParkingStats timeout) and around 1:00–1:05 (CostBreakdown timeout) — each cluster represents exactly 5 seconds of waiting for Firestore to respond before giving up
- `ConnectivityThr` is continuously active — the NetworkMonitor is running and correctly showing the OfflineBanner on both screens
- App CPU usage at **25%** — higher than other scenarios because the timeout coroutine is actively waiting on the IO thread pool for 5 seconds per screen

**Memory:**

- Memory starts at ~192 MB and rises to ~220 MB during Profile loading
- **Sharp drop at ~0:15** — this is the first `withTimeoutOrNull` firing for ParkingStats, the coroutine is cancelled and GC runs immediately
- Memory stays flat between 0:15 and 1:00 — no allocations during the idle period between screens
- Only **1 GC event** at ~0:15 — the timeout mechanism is clean and releases memory promptly

**Comparison — All 5 Scenarios**

| **Metric** | **S1 Firestore** | **S2 LRU Hit** | **S3 Cold+JSON** | **S4 Offline+Cache** | **S5 Offline+NoCache** |
|---|---|---|---|---|---|
| Thread count | 94 | 87–88 | 91 | 93 | 88 |
| GC events | 2 | 1 | 1 | 1 | 1 |
| DefaultDispatcher | Active | Idle | Idle | Idle | Idle |
| App CPU % | Low | Low | Low | Low | 25% |
| Memory peak | ~224 MB | Stable | ~224 MB | ~230 MB | ~220 MB |
| Data source | Firestore | LRU | DataStore+JSON | LRU/JSON | Error state |

**No additional optimizations needed for Scenario 5** — the timeout mechanism works correctly and the error state is shown cleanly without crashing or leaking memory. The 25% App CPU is expected and unavoidable — it represents the coroutine waiting on the IO thread during the 5-second timeout.

---

### Stage 2: Micro-Optimizations

---

#### ParkingStats Feature

**Optimization #1 — Avoid unnecessary objects inside loops**

*Before (`ParkingStatsViewModel.kt` — versión anterior):*

```kotlin
// Inside mapNotNull — new Calendar created on EVERY record iteration
val cal = Calendar.getInstance(bogota)
cal.time = date
```

*After (`ParkingStatsViewModel.kt` — versión nueva):*

```kotlin
// Class-level reusable Calendar — allocated ONCE for the ViewModel lifetime
private val reusableCalendar = Calendar.getInstance(bogotaTimezone)

// Inside loop:
reusableCalendar.time = date
```

---

**Optimization #4 — Indexed loops instead of forEach/iterator**

*Before (`ParkingStatsScreen.kt` — versión anterior):*

```kotlin
data.forEach { (day, avgHours) ->
    val fraction = ...
}
```

*After (`ParkingStatsScreen.kt` — versión nueva):*

```kotlin
val entries = data.entries.toList()
for (i in 0 until entries.size) {
    val day      = entries[i].key
    val avgHours = entries[i].value
}
```

---

**Optimization #5 — ArrayMap instead of HashMap/Map**

*Before (`ParkingStatsViewModel.kt` — versión anterior):*

```kotlin
val sessionsByDay = records
    .mapNotNull { ... }
    .groupingBy { it }
    .eachCount() // returns HashMap
```

*After (`ParkingStatsViewModel.kt` — versión nueva):*

```kotlin
val sessionsByDay = ArrayMap<String, Int>(7)
for (i in 0 until records.size) {
    sessionsByDay[dayName] = (sessionsByDay[dayName] ?: 0) + 1
}
```

---

**Optimization #12 — Lifecycle onCleared**

*Before — no cleanup at all in either ViewModel*

*After (`ParkingStatsViewModel.kt`):*

```kotlin
override fun onCleared() {
    super.onCleared()
    lruTimestamps.clear()
    lruCache.evictAll()
}
```

*After (`CostBreakdownViewModel.kt`):*

```kotlin
override fun onCleared() {
    super.onCleared()
    auth.currentUser?.email?.let { CostBreakdownCache.remove(it) }
}
```

---

### Stage 3: Analysis post-Micro-Optimizations

#### Both ParkingStats and CostBreakdown

### Post-Optimization Analysis — Live Telemetry

**Scenario 1 — ParkingStats + CostBreakdown, first open with network connection**

<img width="1755" height="850" alt="image" src="https://github.com/user-attachments/assets/cbae5f03-af61-45f4-8530-bad8f69fe84c" />

**CPU:**

- Thread count reduced from **104–110 to 94 threads** — a reduction of 10–16 threads, directly attributable to the elimination of iterator objects and the reuse of the Calendar instance across coroutines
- CPU spikes are more contained and shorter in duration compared to the pre-optimization recordings
- `DefaultDispatcher` activity is less prominent — the indexed loops and `ArrayMap` operations complete faster than the previous `groupBy`/`associateWith`/`sortedByDescending` chain
- Main thread shows less sustained work — no prolonged yellow blocks on `art_parking_app`

**Memory:**

- Only **2 GC events** visible (trash icons at ~0:30 and ~0:45) compared to **5–6 GC events** clustered between 1:00–1:30 in the pre-optimization recording
- Memory curve is **smoother and more stable** — no sharp spikes during ParkingStats or CostBreakdown loading
- Peak memory stays well below 256 MB throughout the entire session
- Memory settles at a stable plateau after each screen load, confirming that `onCleared()` is releasing resources correctly when navigating away

### Comparison Summary

| **Metric** | **Pre-Optimization** | **Post-Optimization** | **Improvement** |
|---|---|---|---|
| Thread count | 104–110 | 94 | −10–16 threads |
| GC events | 5–6 clustered | 2 spread out | −60% GC events |
| Memory spikes | Sharp spike at ~1:15 | Smooth plateau | Eliminated |
| CPU during stats load | Sustained high | Short contained bursts | Reduced duration |

**Conclusion:** The micro-optimizations produced measurable improvements across all three profiler metrics. The most significant gains are the reduction in GC pressure — fewer short-lived objects means the Garbage Collector runs less frequently — and the lower thread count from eliminating iterator allocations. The memory behavior is noticeably more stable, which confirms that replacing HashMap with ArrayMap and reusing the Calendar instance are working as intended.
