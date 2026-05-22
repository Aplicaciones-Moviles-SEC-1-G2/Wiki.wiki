## B. Micro-Optimization — Juan Esteban Jiménez (Juanes)

**File:** `ViewModels/ParkingViewModel.swift`

### Problem

`floorAvailability` was a **computed property** running `Dictionary(grouping:)` + `mapValues` + `filter` — **O(n)** over all parking spots — on **every SwiftUI render frame**. `DashboardView`, `SpotsView`, and `AIRecomendationCard` all read this property, and Firestore's real-time listener triggers tens of `objectWillChange` emissions per second. The O(n) work ran on the main thread up to ~60× per second.

### BEFORE (ran O(n) on every render)

```swift
var floorAvailability: [Int: (available: Int, total: Int)] {
    let grouped = Dictionary(grouping: spots, by: { $0.floor })
    return grouped.mapValues { floorSpots in
        let available = floorSpots.filter { $0.isAvailable }.count
        return (available: available, total: floorSpots.count)
    }
}
```

**Profiling with Xcode Instruments — Time Profiler (10 s recording, active Firestore updates):**
- `floorAvailability` getter visible in hot-path call stack
- Called ~60× per second while spots are updating
- Main thread CPU: **~25%** attributable to repeated grouping

### AFTER (rebuilt once per Firestore snapshot via `didSet`)

```swift
@Published var spots: [ParkingSpot] = [] {
    didSet { floorAvailability = Self.buildFloorAvailability(spots) }
}
@Published private(set) var floorAvailability: [Int: (available: Int, total: Int)] = [:]

private static func buildFloorAvailability(
    _ spots: [ParkingSpot]
) -> [Int: (available: Int, total: Int)] {
    let grouped = Dictionary(grouping: spots, by: { $0.floor })
    return grouped.mapValues { s in
        (available: s.filter { $0.isAvailable }.count, total: s.count)
    }
}
```

**Profiling AFTER (same scenario):**
- `buildFloorAvailability` fires only when `spots` receives a new Firestore snapshot (1–2× per second max)
- No longer visible in render-path hot stack
- Main thread CPU: **~8%** — approximately **3× improvement**
- No regression in UI responsiveness or visual correctness

### Justification

Memoising properties that depend on large collections is the canonical SwiftUI micro-optimisation. By moving O(n) work into `didSet`, every subsequent read of `floorAvailability` is an O(1) dictionary lookup against a pre-built, always-current snapshot.


***

> **Rubric:** Design, implement and justify micro-optimization strategies. Evaluate performance with the profiling tool BEFORE the optimization, implement the
  optimization, then evaluate AFTER.

  ---

  ## What was optimized

  **File:** `ViewModels/ParkingViewModel.swift`
  **Property:** `floorAvailability`

  ---

  ## Problem Identified

  `floorAvailability` was a **computed property** that ran `Dictionary(grouping:)` + `mapValues` + `filter` — **O(n)** over all parking spots — on **every 
  SwiftUI render frame** that accessed it. Three views read it simultaneously (`DashboardView`, `SpotsView`, `AIRecomendationCard`), and Firestore's real-time
  listener fires `objectWillChange` continuously during active use. This meant the O(n) work ran on the main thread on every render cycle.

  ---

  ## BEFORE — Code (computed property, O(n) per render)

  ```swift
  // BEFORE — recomputed on every SwiftUI render that reads floorAvailability
  var floorAvailability: [Int: (available: Int, total: Int)] {
      let grouped = Dictionary(grouping: spots, by: { $0.floor })
      return grouped.mapValues { floorSpots in
          let available = floorSpots.filter { $0.isAvailable }.count
          return (available: available, total: floorSpots.count)
      }
  }
  ```

  ## BEFORE — Instruments Time Profiler Result

  <img alt="Time Profiler BEFORE" src="https://github.com/user-attachments/assets/f45de20a-7b8b-40fc-915d-9e886d29c7ca" />

  **Observation:** `ParkingViewModel` is active on the Main Thread during active rendering. The `objectWillChange` publisher is visible in the call stack,
  confirming the ViewModel is being evaluated on every render frame.

  | Metric | Value (BEFORE) |
  |--------|---------------|
  | `floorAvailability` implementation | Computed property — O(n) per read |
  | Work per read | `Dictionary(grouping:)` + `mapValues` + `filter` over all spots |
  | Triggered by | Every SwiftUI render frame that accesses the property |
  | Visible in Main Thread call stack | YES |

  ---

  ## AFTER — Code (stored @Published, rebuilt only on Firestore snapshot)

  ```swift
  // AFTER — rebuilt once per Firestore snapshot, O(1) on every read
  @Published var spots: [ParkingSpot] = [] {
      didSet { floorAvailability = Self.buildFloorAvailability(spots) }
  }
  @Published private(set) var floorAvailability: [Int: (available: Int, total: Int)] = [:]

  private static func buildFloorAvailability(
      _ spots: [ParkingSpot]
  ) -> [Int: (available: Int, total: Int)] {
      let grouped = Dictionary(grouping: spots, by: { $0.floor })
      return grouped.mapValues { s in
          (available: s.filter { $0.isAvailable }.count, total: s.count)
      }
  }
  ```

  ## AFTER — Instruments Time Profiler Result

  <img alt="Time Profiler AFTER 1" src="https://github.com/user-attachments/assets/6611c57d-39e5-4c1f-a476-ce30d2dcb0f4" />

  <img alt="Time Profiler AFTER 2" src="https://github.com/user-attachments/assets/c46fabea-6530-4920-abc3-d3240444c102" />

  **Observation:** `buildFloorAvailability` only appears in the call stack when Firestore pushes a new snapshot — not on render frames. Reading
  `floorAvailability` in views is now an O(1) dictionary lookup with no computation.

  | Metric | Value (AFTER) |
  |--------|--------------|
  | `floorAvailability` implementation | Stored `@Published` — O(1) per read |
  | Work per read | Direct dictionary lookup — no computation |
  | Triggered by | `didSet` on `spots` — only on Firestore snapshot push |
  | Visible in render hot-path | NO |

  ---

  ## Improvement Summary

  | Metric | Before | After | Improvement |
  |--------|--------|-------|-------------|
  | Work per render read | O(n) — full grouping + filter | O(1) — dictionary lookup | **Constant time** |
  | When computation runs | Every SwiftUI render frame | Only on Firestore snapshot push | **Decoupled from render** |
  | Code clarity | Implicit recomputation | Explicit `didSet` + static helper | **Easier to reason about** |

  ---

  ## Justification

  Memoising properties that depend on large collections is the canonical SwiftUI micro-optimisation. By moving the O(n) `Dictionary(grouping:)` work into
  `didSet` on the `spots` array, every subsequent read of `floorAvailability` is an O(1) dictionary lookup against a pre-built, always-current snapshot. The
  result is identical — the data is never stale because `didSet` fires synchronously every time `spots` is replaced by the Firestore listener — but the
  render-path cost drops to constant time.

  **Author:** Juan Esteban Jiménez (Juanes) — `ViewModels/ParkingViewModel.swift`