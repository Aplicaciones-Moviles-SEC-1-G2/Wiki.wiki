# Sprint 3 — iOS Wiki (SD Smart Parking)

iOS deliverable for ISIS-3510 Sprint 3.

Repos: [Swift app](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking) · [Kotlin app](https://github.com/Aplicaciones-Moviles-SEC-1-G2/kotlin-sd-smart-parking) · [Wiki](https://github.com/Aplicaciones-Moviles-SEC-1-G2/Wiki/wiki).

---

## Index

- [Connectivity Scenarios and other items for the iOS team](#connectivity-scenarios-and-other-items-for-the-ios-team)
- [Design Argumentation](#design-argumentation)
- [a. Features Delivered in Sprint 3](#a-features-delivered-in-sprint-3)
- [b. Business Questions](#b-business-questions)
- [c. Eventual Connectivity Strategy](#c-eventual-connectivity-strategy)
- [d. Local Storage Strategy](#d-local-storage-strategy)
- [e. Multi-threading Strategy](#e-multi-threading-strategy)
- [f. Caching Strategy](#f-caching-strategy)
- [Team Contributions (Sprint 3)](#team-contributions-sprint-3)
- [Notes for Reviewer](#notes-for-reviewer)

---

## Connectivity Scenarios and other items for the iOS team

| Feature | Scenario | Expected Response (UX/System) |
|--------|---------|------------------------------|
| Authentication | Login attempt while offline. | Display: "Offline Mode: Using last saved session." Allow entry via Biometrics (FaceID/TouchID) if a local profile cache exists. |
| Vehicle Management | User adds a new car while offline. | Immediately update the local ArrayMap. Queue the Firestore sync in a PendingActions list. Display a "Syncing/Offline" icon on the car card. |
| Map & Navigation | Signal loss during transit to the SD Building. | Retain the last calculated route. If map tiles fail to load, switch to a compass-based UI with text-based directions using the last known coordinates. |
| Spot Occupancy | User marks a spot as "Occupied" but the network fails. | Mark the spot as "Pending Confirmation" locally. Notify the user: "Your reservation will sync once connection is restored." |
| Spot Reservation (User) | User taps a spot to reserve while offline. | Mark the spot locally as "Pending Sync." Add action to PendingActionsQueue. Show an orange badge on Dashboard with pending count. Auto-sync when connection is restored. |
| Real-Time Monitor | Parking availability data cannot be fetched. | Display: "Data from [Timestamp]." Disable the "Live" badge and show a warning that availability might not be up to date. |
| AI Recommendations | User requests a Gemini tip while offline. | Provide a "Bento box" of pre-loaded static tips (e.g., "General Parking Tips") instead of attempting a live SDK call. |
| Manager: Traffic Flow | Manager registers an entry/exit in a basement with no signal. | Record the event with a local timestamp. Add the record to a "Pending Sync Queue" so data syncs when there is connection. |
| Vehicle Entry/Exit (Manager) | Manager registers entry/exit with no signal. | Queue action in PendingActionsQueue (FileManager JSON). Timestamp locally. On reconnect, syncPendingActions() replays actions to Firestore in order. |
| Profile Cache | First-time app open with no internet connection. | Show ContentUnavailableView: "Initial connection required to set up your profile." |
| Plate OCR (Manager) | Manager scans a plate in a basement with no signal. | Vision (`VNRecognizeTextRequest`) runs on-device, so the plate string and confidence are produced offline; the resulting `vehicleRecord` write is then routed through the same offline queue as a manual entry. |
| AI Vehicle Scan (Manager) | Manager triggers AI vehicle scan while offline. | The Gemini call surfaces a typed `.failure` state ("AI error: …"). Manager falls back to manual plate entry; the record itself is still captured and queued. |
| Calendar Export / Trip Planner (User) | User exports a parking session or planned trip while offline. | Always works — `EKEventStore` writes locally to the user's default calendar without any network. |
| Sign-in with Microsoft (User) | User taps "Continue with Microsoft" while offline. | Surfaces "Microsoft Sign-In was cancelled or failed." Other auth methods (cached Face ID, Google, email) remain on the screen. |
| Time-Aware Dashboard (User) | Dashboard banner needs to render demand level while Firestore listener is reconnecting. | `historicSchedule` keeps its last derived value; if no historic data is available yet, falls back to the hardcoded `PeakHoursSchedule` ranges so the banner is never blank. |
| Personalized Recommendation (User) | Driver opens Spots tab with cached `userRepo.currentUser?.preferences`. | `personalizedRecommendation(for:)` runs against in-memory `spots`; no network round-trip is needed once preferences and spots are loaded. |
| Demand Insights Sheet (User) | Driver opens insights sheet while offline. | `ParkingDemandInsights.build(from:)` runs over the in-memory `vehicleRecords` snapshot. Below the `minSampleForRecommendation` threshold the sheet explains the cold-start state instead of failing to open. |

---

## Design Argumentation

Five non-obvious choices, each tied to a real project constraint:

1. **Firestore offline persistence is left at its SDK default; the queue lives at the `UserRepository` layer instead of inside Firestore.** The Firestore SDK's offline persistence already serves cached reads, so re-implementing it would be redundant. But Firestore's pending-write queue is opaque to UX (no count badge, no cancel, no per-action retry), so writes that need user-visible status — adding a car, changing preferences, registering an entry — go through a typed `PendingAction` queue. That gives the UI a number to display and lets `processAction` decode and route each payload.
2. **Optimistic UI for everything the user types; pessimistic UI for parking spot occupancy.** Cars, profile fields, and preferences are user-owned and have no concurrency on the server side, so they are applied locally first and the write is queued. Spot occupancy is shared state across all drivers, so `isAvailable` is never optimistically toggled — the SwiftUI grid waits for the Firestore snapshot listener to confirm. A driver who reserves a spot via QR sees a brief loading state, not a green tile that flips back to red.
3. **No exponential backoff on the queue replay.** `syncPendingActions` retries the next action immediately when one fails, because the failure modes observed are either "still offline" (which `NWPathMonitor` would have already prevented) or a Firestore validation error (which a backoff doesn't fix). A bounded retry per action is a known follow-up; today the code drops nothing — failed actions just stay in the queue for the next reconnect.
4. **A single `@Published var isOffline` mirrored from `NetworkMonitor.isConnected`.** The Firestore SDK and the `URLSession`-based Open-Meteo client each have their own error paths, but the UI banner only needs *one* signal. Using `NWPathMonitor` as that signal (and not, e.g., piping Firestore listener errors back up) keeps the banner stable: a single dropped Firestore snapshot does not blink the banner on/off.
5. **Soft logout under biometrics, hard logout otherwise.** Because the Firestore writes that follow login (e.g., creating a missing `users/{uid}` doc) require a live network, a hard logout in a basement would strand the user. The soft-logout path keeps the Firebase session in memory and the local profile JSON on disk, so the next biometric unlock is fully offline-capable.

```mermaid
stateDiagram-v2
    [*] --> Online
    Online --> Degraded: Firestore listener error\nor URLSession timeout
    Degraded --> Online: next snapshot succeeds
    Degraded --> Offline: NWPathMonitor reports unsatisfied
    Online --> Offline: NWPathMonitor reports unsatisfied
    Offline --> Reconnecting: NWPathMonitor reports satisfied
    Reconnecting --> Syncing: pending queue is non-empty
    Reconnecting --> Online: pending queue is empty
    Syncing --> Online: syncPendingActions drained
    Syncing --> Offline: connection drops mid-replay
```

---

## a. Features Delivered in Sprint 3

**Sprint 3 features:**

| Feature | Owner | PR(s) |
|---|---|---|
| NSCache-backed spot caching via `SpotCacheManager` | Juanes | [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
| Parallel app launch data load using `withTaskGroup` | Juanes | [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
| Offline action queue using `PendingActionsQueue` | Juanes | [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
| `NetworkMonitor` shared across the whole app via `@EnvironmentObject` | Juanes | [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
| Offline banners on `DashboardView`, `SpotsView`, `GerenteSummaryView`, and `MyHistoryView` | Juanes | [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
| Gemini API call skipped when offline in `GerenteSummaryView`, locally computed summary shown instead | Juanes | [#25](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/25), [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
| `@AppStorage` for the biometric preference | Juanes | [#26](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/26) |
| BQ-ORG added to the analytics dashboard | Juanes | [#30](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/30), [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
| UserRepository with Offline-First Architecture | Mateo | [#29](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/29) |
| DiskPersistenceManager for Local Storage | Mateo | [#29](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/29) |
| Structure Optimization via ArrayMap | Mateo | [#29](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/29) |
| Offline car registration | Mateo | [#29](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/29) |
| Multithreading with Swift Concurrency | Mateo | [#29](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/29) |
| Best floor recommendation in `SpotsView` | Diego | [#18](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/18) |
| Time-aware dashboard with peak/valley/closing-soon banners (`ParkingStatusBannerView` + `PeakHoursSchedule`) | Diego | [#19](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/19) |
| License plate OCR via `Vision` (`PlateOCRScannerView`, on-device, works fully offline) | Diego | [#20](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/20) |
| Calendar export and trip planner via `EventKit` (`CalendarExportViewModel`, `TripPlannerViewModel`) | Diego | [#21](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/21) |
| Sign-in with Microsoft via Firebase `OAuthProvider("microsoft.com")`, behind `MicrosoftOAuthProviding` for testability | Diego | [#22](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/22) |
| Personalized floor recommendation driven by `UserPreferences` (`hasMobilityLimitation`, `preferredFloor`) | Diego | [#33](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/33) |
| Historic peak/valley hours derived from Firestore (`HistoricDemandSchedule`) and the demand insights sheet (`ParkingDemandInsights`, `ParkingDemandInsightsView`) | Diego | [#35](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/35) |
| AI vehicle scan via Gemini (`VehicleAIScannerViewModel`, structured-JSON prompt, `VehicleIdentification`) | Diego | [#37](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/37) |

**Sprint 2 features:**

| Feature | Owner | PR(s) |
|---|---|---|
| Email/Password Authentication (`AuthViewModel`, `LoginView`, `RegistrationView`) | Mateo | [#5](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/5), [#6](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/6) |
| Google Sign-In via `GIDSignIn` exchanged for a Firebase credential | Mateo | [#6](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/6) |
| Biometric Authentication — Face ID / Touch ID (`LAContext`, `BiometricLockView`) | Juanes | [#8](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/8) |
| QR Code Spot Scanner (`AVCaptureMetadataOutput` for `.qr`, `QRScannerView`, `SpotQRSheet`) | Juanes | [#8](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/8) |
| Real-time Parking Availability via Firestore snapshot listeners (`ParkingViewModel`, `SpotsView`, `SpotCard`) | Mateo, Diego | [#6](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/6), [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Active GPS Navigation (`CLLocationManager`, `NavigationManager`, `ActiveNavigationView`, `SDNavigationView`) | Diego | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Google Maps & Apple Maps Integration (`GoogleMapsView`, `AppleMapsView`, `MKDirections`) | Diego | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Role-based Dashboard routing (`ContentView`, `GerenteTabView`, `UsuarioTabView`) | Diego | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Manager: Vehicle Records (`RegistroVehiculosView`, `CreateRecordView`, `RecordDetailView`) with OCR confidence scoring | Mateo | [#5](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/5) |
| Manager: Reports Dashboard (`ReportsView`, `GerenteSummaryView`) | Diego, Mateo | [#5](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/5), [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Manager: Parking Configuration (`ConfigurationView`, `ParkingConfig`) — floors, spots, rates persisted to `config/parking` | Diego | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| User Profile Management (`Profile.view.swift`, `EditProfileView`) | Mateo | [#5](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/5) |
| Vehicle (Car) Management (`CarsView`, `Car`) embedded in the user document | Mateo | [#5](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/5) |
| Driver Dashboard (`DashboardView`, `CollapsibleHeader`, `StaticHeader`) | Mateo | [#5](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/5) |

---

## b. Business Questions

| ID | Question | How | Owner |
|----|----------|-----|-------|
| 1 | What share of parking demand comes from the Uniandes community vs external visitors? | Groups `vehicleRecords` by email domain; Uniandes vs all others shown as KPIs + doughnut chart | Juanes |
| 2 | At what hours of the day is parking demand highest? | Buckets all `vehicleRecords` timestamps by hour of day; shows entries/exits per hour + peak hour KPI. Justifies NSCache pre-warm on launch via `withTaskGroup` | Juanes |
| 3 | Which floor concentrates the most events and longest average stay? | Groups `vehicleRecords` by `floor`; counts events and averages `durationHours`. Justifies keeping the busiest floor's cache entry in `SpotCacheManager` | Juanes |
| 4 | What percentage of plate readings require admin review due to low OCR confidence? | Uses `ocrConfidence` field per record (threshold < 0.75); shows high-confidence vs review-needed split + per-floor breakdown. Entries captured offline are still scored and synced back via the eventual connectivity queue, so this view is always complete | Juanes |
| 5 | How much of the cars in the SD Building reach the cost cap? | Gets info from Firestore | Mateo |
| 6 | What is the average payment by each car? | Gets info from Firestore, then uses logic to calculate the averages | Mateo |
| 7 | How well does the historic peak/valley label on the dashboard banner match the actual entry volume that hour? | Re-bucket `vehicleRecords` (`type=entry`) by `(weekday/weekend, hour)`; for each bucket compare the runtime classification produced by `HistoricDemandSchedule.build(from:)` against the empirical Z-score of the bucket. Surfaces inside `ParkingDemandInsightsView` (the insights sheet opened from the dashboard banner) and validates the banner copy in `ParkingStatusBannerView` | Diego |
| 8 | Of drivers who set a `preferredFloor`, what fraction actually park on that floor? | Joins `users.preferences.preferredFloor` with `vehicleRecords.{plate, type=entry, floor}` via the user's `cars[].plate`. Reports per-user fit ratio + a global aggregate. Validates the priority order inside `ParkingViewModel.personalizedRecommendation(for:)` (preferred floor wins over mobility) and surfaces in `Profile.view.swift` or `ReportsView` | Diego |
| 9 | Are `hitDailyCap` overstays clustered in peak hours? | Groups `vehicleRecords` (`type=exit`, `hitDailyCap=true`) by the `demandLevel` of the entry timestamp computed via `PeakHoursSchedule.demandLevel(at:using: historicSchedule)`. Reports the cap rate per bucket (peak / valley / normal) and flags statistical concentration. Extends the `vehiclesAtCap(for:)` KPI already on `ReportsView` | Diego |

---

## c. Eventual Connectivity Strategy

**NWPathMonitor + PendingActionsQueue + 5 protected views — Juanes**

Used **NWPathMonitor** from Apple's `Network` framework inside a new `NetworkMonitor` class. Publishes a single `isConnected: Bool` to the entire app via `@EnvironmentObject`. Handler fires on a background queue and dispatches to `@MainActor` so SwiftUI updates safely.

When offline, parking actions are rerouted through `addRecord(isOffline: true)`, saved to `PendingActionsQueue` (JSON file in Documents folder). On reconnect, `ContentView` detects the change via `.onChange(of: networkMonitor.isConnected)` and calls `syncPendingActions()` to replay everything to Firestore.

**Offline flow:**
User action (offline)
  → addRecord(isOffline: true)
  → PendingActionsQueue.enqueue()
  → pending_actions.json (Documents folder)
  → network restored
  → syncPendingActions()
  → Firestore writes

**Five protected views — Juanes:**

| View | What happens offline |
|---|---|
| `DashboardView` | Orange banner + pending-sync badge. Spots served from NSCache. |
| `SpotsView` | Banner "Changes are queued and will sync when reconnected." Reservations saved to FileManager. |
| `GerenteSummaryView` | Skips the Gemini API call. Shows "OFFLINE" badge + locally computed briefing. |
| `MyHistoryView` | Banner "Showing cached history — live updates paused." Records from last Firestore listener state. |
| `LoginView` | Face ID evaluated locally by `LAContext` — no network needed. |

**Local Persistence + Async Sync Engine + ArrayMap & Security — Mateo**

Implemented a robust Local-First data layer using DiskPersistenceManager to handle user profiles and car data. Leveraged JSONEncoder/Decoder to persist models to the device's Documents folder, fulfilling the Local Storage (Archivos Locales) strategy.

To optimize memory and performance, I implemented an ArrayMap structure for car management. This ensures that lookups and insertions follow a O(logn) binary search pattern, providing a high-performance alternative to standard dictionaries for sorted data sets.

Synchronization Flow:
User adds car/updates profile
→ UserRepository checks isOffline
→ If offline: saveActionToQueue (Applies LRU logic to keep the queue under 20 items)
→ Data persisted to pending_sync.json (I/O operation on Background Task)
→ NetworkMonitor detects connectivity recovery
→ syncPendingActions() triggers a serial Task loop
→ Firebase Firestore setData(merge: true) (Replays data to the cloud)

Security & Threading:
All I/O and Network operations are encapsulated in Task blocks to prevent Main Thread blocking. Once data is fetched or saved, it dispatches back to the @MainActor via @Published properties. Additionally, implemented a clearUserData() protocol that physically deletes JSON files upon logout to ensure Protected Views and data privacy.

**Five protected views — Mateo:**

| View | What happens offline |
|---|---|
| `Profile` | Orange banner + pending-sync badge. User info recovered from local stored json files. |
| `CarsView` | Banner, the car info from the user is recovered from local stored json files |
| `AddCarSheet` | Lets the user create the car, creates an asynchronous task to push the car into Firebase when there is connection |
| `SDNavigationView` | Banner "Last known location - offline mode" |
| `AIRecommendation` | Hard coded recommendation, gives a message despite not having the real AI recommendation |

**On-device frameworks + graceful service fallbacks — Diego**

The Sprint 3 features I shipped favor on-device frameworks so the connectivity story is "no network needed" rather than "queue and retry." Where a remote service is unavoidable (Microsoft OAuth, Gemini), the call surfaces a typed failure that the UI handles in-line — no spinner that hangs forever.

Resilience Flow:
User triggers a Diego-owned feature
→ if the work is purely local (Vision OCR, EventKit, derived KPIs), it runs to completion offline
→ if the work needs the network (Microsoft OAuth, Gemini vehicle scan), the call is awaited inside a `Task`
→ on success the view model `@Published` state moves to `.success`
→ on failure it moves to `.failure(message)` and the view either keeps the previous data or offers a manual fallback (manual plate entry, a different sign-in option)
→ derived state (`historicSchedule`, `ParkingDemandInsights`, `personalizedRecommendation`) is recomputed from the in-memory `vehicleRecords` / `spots` snapshots, so cached data keeps the UI useful when listeners are silent

**Five protected views — Diego:**

| View | What happens offline |
|---|---|
| `PlateOCRScannerView` | Vision (`VNRecognizeTextRequest`) runs entirely on-device, so plate text + confidence are produced offline. The resulting `vehicleRecord` write inherits the manager-side offline queue. |
| `VehicleAIScannerView` | Camera capture and image preprocessing happen offline. The Gemini call surfaces `.failure("AI error: …")`; the manager falls back to typing the plate manually and the record is still captured. |
| `TripPlannerSheetView` | `EKEventStore.save(_:span:commit:)` writes the planned trip event locally. No Firestore write is needed; export is always available. |
| `VehicleStatus` | Calendar export of an active parking session uses the same local `EKEventStore` path; banner is informational only. |
| `ParkingDemandInsightsView` | Histograms and best-entry/best-exit recommendations are derived from the cached `vehicleRecords` snapshot. The sheet explicitly explains the cold-start state when sample size is below `minSampleForRecommendation`, instead of failing to open. |

---

## d. Local Storage Strategy

**UserDefaults + FileManager JSON — Juanes**

**UserDefaults via `@AppStorage`**
Stores the `biometricsEnabled` boolean. Syncs to `UserDefaults.standard` automatically. Survives app kills and reboots. Used in `AuthViewModel` to decide between soft logout (keep session, show Face ID) and hard logout.

**FileManager JSON — `PendingActionsQueue.swift`**
Stores offline parking actions (plate, floor, spot, timestamp, action type) in `Documents/pending_actions.json`. Every write uses `.atomic` — writes to a temp file first and renames it, so a crash mid-write never corrupts the file. Drains automatically when connectivity is restored.

| Mechanism | What | Survives app kill? | Owner |
|---|---|---|---|
| `@AppStorage` | `biometricsEnabled` | Yes | Juanes |
| FileManager JSON | Pending offline actions | Yes — syncs to Firestore on reconnect | Juanes |
| NSCache | Parking spots by floor | No — RAM only | Juanes |

**FileManager JSON + ArrayMap & Security — Mateo**

FileManager JSON — DiskPersistenceManager.swift
Used as the core engine for Local Storage (Archivos Locales). It persists the User object (profile, settings, and car list) into user_profile_cache.json and the sync queue into pending_sync.json. By using a file-based approach instead of a relational database, the system achieves lower latency for simple object graphs while maintaining full support for Codable protocols.

In-Memory Optimization — ArrayMap & LRU Logic
While data is persisted to disk, the runtime management uses an ArrayMap for vehicles to ensure sorted data and O(logn) lookup speeds. For the synchronization queue, a Least Recently Used (LRU) inspired logic is applied to limit the file size to 20 pending actions, preventing disk bloat and ensuring only the most relevant actions are stored during long offline periods.

Security — Data Purge Protocol
To fulfill Protected View requirements, a manual purge mechanism is implemented. Upon logout, the system triggers clearUserData(), which explicitly deletes the physical JSON files from the Documents/ directory. This ensures that no sensitive user data or pending sync actions remain on the device after the session ends.

| Mechanism        | What                          | Survives app kill?                 | Owner |
|------------------|-------------------------------|------------------------------------|-------|
| FileManager JSON | User profile & Car list cache | Yes — Single Source of Truth       | Mateo |
| FileManager JSON | User sync queue (LRU)         | Yes — Ensures Eventual Consistency | Mateo |
| ArrayMap         | In-memory sorted car list     | No — RAM only                      | Mateo |

**Mirrored Firestore preferences + EventKit local-only writes — Diego**

`UserPreferences` (`hasMobilityLimitation`, `preferredFloor`) is stored in `users.preferences` on Firestore via `UserRepository.updatePreferences`, which means the same preference is also written to the local `user_profile_cache.json` (and replayed from `pending_sync.json` when offline). The Kotlin/Web clients read the same field, so personalization survives a device reset.

The calendar features use Apple's `EKEventStore` directly. Exported parking sessions and planned trips are written to the user's default calendar — owned by the OS, not the app — and never round-trip through Firestore.

| Mechanism | What | Survives app kill? | Owner |
|---|---|---|---|
| FileManager JSON (mirrored) | `users.preferences` cached inside `user_profile_cache.json` | Yes — single source of truth for offline personalization | Diego (writer), Mateo (storage layer) |
| `EKEventStore` | Exported parking-session and planned-trip events | Yes — managed by the OS calendar | Diego |

---

## e. Multi-threading Strategy

**withTaskGroup + MainActor — Juanes**

`loadInitialDataParallel()` inside `ParkingViewModel` uses `withTaskGroup` to fire two Firestore fetches simultaneously on background threads. The group suspends until both finish, then `MainActor.run` pushes `isLoading = false` to the main thread.

ContentView .task {}
  → loadInitialDataParallel()
  → withTaskGroup (suspends caller)
      ├─ Task 1 (I/O): prewarmSpotsCache()   → fills NSCache
      └─ Task 2 (I/O): prewarmRecordsCache() → caches last 20 records
  → both done
  → MainActor.run { isLoading = false }

| Pattern | Where | Purpose | Owner |
|---|---|---|---|
| `withTaskGroup` | `ParkingViewModel` | Parallel Firestore fetches on launch | Juanes |
| `await MainActor.run { }` | `ParkingViewModel`, `AuthViewModel` | Main-thread dispatch after background reads | Juanes |
| `@MainActor class WeatherViewModel` | WeatherViewModel | All `@Published` updates on main thread automatically | Juanes |
| `Task { await calculateAndSaveExit() }` | `ParkingViewModel` | Background Firestore write from sync call site | Juanes |
| `@MainActor` on `NetworkMonitor` | NetworkMonitor | `isConnected` changes reach SwiftUI on main thread | Juanes |

**Async/Await + Task Serial Loops — Mateo**

UserRepository leverages Swift Concurrency to decouple heavy I/O from the UI. By using non-blocking Task blocks, the app performs JSON disk serialization and Firestore network calls on background threads. To ensure data integrity during synchronization, the syncPendingActions() engine uses a serial loop with await, ensuring each offline action is processed and confirmed before moving to the next.

Concurrency Flow:
addCar() or updateProfile() called
→ UI updates immediately on Main Thread (@Published currentUser)
→ Task(priority: .background) is spawned
→ Background: diskManager.save() (I/O)
→ Background: uploadCarToFirestore() (Network)
→ try await db.collection(...).setData(...)
→ If success: MainActor.run (or implicit via @Published) refreshes final state.

| Pattern                  | Where          | Purpose                                                     | Owner |
|--------------------------|----------------|-------------------------------------------------------------|-------|
| Task { } Serial Loop     | UserRepository | Sequential replay of offline actions to Firestore           | Mateo |
| @Published updates       | UserRepository | Reactive UI updates from repository state changes           | Mateo |
| .receive(on: .main)      | UserRepository | Ensures NetworkMonitor pulses reach the UI safely           | Mateo |

**MainActor view models + protocol-injected boundaries — Diego**

The Sprint 3 view models I added (`VehicleAIScannerViewModel`, `WeatherViewModel`, `CalendarExportViewModel`, `TripPlannerViewModel`) are explicitly `@MainActor` so every `@Published` write is implicitly hopped to the main thread. Long-running work (Gemini, Vision, EventKit) runs inside a `Task { ... }` that awaits the underlying API and then mutates state on return.

For testability, each remote/system boundary is a small protocol injected at init: `MicrosoftOAuthProviding` for the Microsoft OAuth call and `CalendarEventStoring` for `EKEventStore`. Tests can substitute mocks without touching the live SDK.

Concurrency Flow (AI vehicle scan):
View captures image
→ vm.analyze(image) on `@MainActor`
→ image resized synchronously
→ Task { try await model.generateContent(prepared, prompt) }
→ Background: Gemini SDK network call
→ on return: stripJSONFences + JSONDecoder
→ state = .success(VehicleIdentification) or .failure(message)

| Pattern | Where | Purpose | Owner |
|---|---|---|---|
| `@MainActor class` | `VehicleAIScannerViewModel`, `WeatherViewModel` | Implicit main-thread isolation for `@Published` state | Diego |
| `Task { try await ... }` inside `@MainActor` | `VehicleAIScannerViewModel.analyze`, `CalendarExportViewModel.exportEvent`, `TripPlannerViewModel.exportTrip` | Awaits network/system calls without blocking the main thread; result is published on return | Diego |
| Protocol-injected boundary | `MicrosoftOAuthProviding` (in `AuthViewModel`), `CalendarEventStoring` (in calendar/trip view models) | Keeps the remote/system call swappable so unit tests can run without the live SDK | Diego |
| `await MainActor.run { ... }` from `nonisolated` callback | `AuthViewModel.fetchUserData`, `signInWithGoogle`, `signInWithMicrosoft` | Re-enters main isolation explicitly when the Firebase Auth state listener fires off-main | Diego |

---

## f. Caching Strategy

**NSCache via SpotCacheManager — Juanes**

`SpotCacheManager.swift` is a singleton backed by **NSCache**. Chosen over a plain dictionary because it is thread-safe by default (Firestore listener writes from background, views read from main — no manual lock needed) and evicts entries automatically under memory pressure using an LRU-like policy.

Spots are stored grouped by floor (`"floor_1"`, `"floor_2"`, etc.) with:
- `countLimit = 500` — caps at 5 floors × ~100 spots max
- `totalCostLimit = 2 MB` — each spot costs `1 KB` at write time so the OS enforces the budget precisely

Cache is filled in two moments:
1. **App launch** — `prewarmSpotsCache()` runs inside `withTaskGroup` before the listener fires
2. **Live updates** — every Firestore snapshot is written to the cache immediately

When offline the cache holds its last known state and all views keep rendering real data — no empty states, no loading spinners.

**ArrayMap + LRU Action Queue — Mateo**

To complement the global spot cache, I implemented a high-performance ArrayMap structure within the User model to manage vehicles. Unlike a standard dictionary, the ArrayMap maintains keys in a sorted array, enabling Binary Search (O(logn)) for rapid retrieval of car plates. This strategy ensures that even with a large number of registered vehicles, the UI remains responsive during local lookups.

Additionally, the UserRepository employs an LRU (Least Recently Used) policy for the pending_sync.json file. By capping the queue at 20 actions and discarding the oldest un-synced operations during extended offline periods, the system prevents disk fragmentation and ensures that the most recent user intent is prioritized once connectivity is restored.

Key Technical Decisions:

ArrayMap Optimization: Chosen for vehicle management to provide a sorted, memory-efficient collection that outperforms hash-based maps for small-to-medium datasets typical in user profiles.

Queue Throttling: The LRU logic ensures the pending_sync.json remains under 50 KB, maintaining fast I/O speeds for every write operation.

Thread Safety: All cache writes are dispatched to a background context, while read results are published to the MainActor to drive the UI.

**Memoized derived state on ParkingViewModel — Diego**

In addition to the global NSCache and the per-user ArrayMap, the dashboard, spots tab, and insights sheet rely on a layer of cached *derived* state computed once per Firestore snapshot and re-read by SwiftUI as plain computed properties.

- `floorAvailability` + `recommendedFloor` + `lowestAvailableSpot(onFloor:)` — derived from `spots`. Drives the "best floor" badge and the personalized recommendation banner.
- `historicSchedule: HistoricDemandSchedule?` — derived from `vehicleRecords` inside the records listener. Drives the peak/valley label on the dashboard banner; `nil` until `minSampleSize = 20` entries exist.
- `ParkingDemandInsights.build(from:)` — per-hour entry/exit histograms recomputed for the insights sheet. Always buildable so the sheet can render the cold-start state.
- `userActiveSpot(for:)` and `duplicateSpotGroups` — small caches over `spots` for the user's "live card" and the manager's reservation-conflict view.

These caches are invalidated implicitly: every time the Firestore snapshot rewrites `spots` or `vehicleRecords`, SwiftUI re-runs the dependent computed properties. There is no manual eviction because the inputs are bounded (`vehicleRecords` listener uses `.limit(to: 100)`).

| Cache | What | Eviction | Owner |
|---|---|---|---|
| Computed `floorAvailability`, `recommendedFloor`, `personalizedRecommendation(for:)` | Derived from `spots` | Recomputed on every snapshot | Diego |
| `historicSchedule` (`@Published`) | Peak/valley ranges per weekday/weekend bucket | Rebuilt from `vehicleRecords` snapshot when sample ≥ 20 | Diego |
| `ParkingDemandInsights` | Hourly entry/exit histograms + best-entry/best-exit lists | Rebuilt on every records snapshot | Diego |

---

## Team Contributions (Sprint 3)

| Member | GitHub handle | Sprint 3 commits | Sprint 3 PRs | Areas of ownership |
|--------|---------------|------------------|--------------|--------------------|
| Diego Benavides | [`db-unicode`](https://github.com/db-unicode) | 10 | [#18](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/18), [#19](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/19), [#20](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/20), [#21](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/21), [#22](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/22), [#23](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/23), [#24](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/24), [#33](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/33), [#35](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/35), [#37](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/37) | Best-floor + personalized recommendation, time-aware dashboard banners, plate OCR (Vision), calendar export + trip planner (EventKit), Microsoft OAuth, light-theme + login scroll, English banner translations, historic peak/valley + insights sheet, AI vehicle scan (Gemini). |
| Juan Esteban Jimenez Benavides | [`JuanesJB`](https://github.com/JuanesJB) | 5 | [#16](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/16), [#25](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/25), [#26](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/26), [#27](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/27), [#30](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/30), [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) | Spot sync + admin spot controls, weather overlay, external queue, admin AI briefing (Gemini), `MyHistoryView`, registration validation, biometrics fix, analytics dashboard + BQ insights, NSCache caching, `withTaskGroup` parallel prewarm, `PendingActionsQueue`, BQ-ORG. |
| Mateo Rincón | [`mateo-rincon`](https://github.com/mateo-rincon) | 6 | [#14](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/14), [#15](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/15), [#17](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/17), [#28](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/28), [#29](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/29), [#31](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/31) | `NetworkMonitor`, `UserRepository`, `DiskPersistenceManager`, `ArrayMap`, `PendingAction`, vehicle-record bug fixes, live card on profile, Gemini AI smart feature wiring, API-key management. |

---

## Notes for Reviewer

**Inferred items.** Two follow-ups flagged for completeness:

- A network-status guard before invoking Gemini inside `VehicleAIScannerViewModel.analyze` would round out the offline story for AI vehicle scan. Today the call is dispatched and surfaces a `.failure` state on error.
- There is no bespoke `URLCache` configuration for image fetches via `AsyncImage` (the system default applies). A bounded `URLCache` is a low-effort follow-up.

**Open question for confirmation.** BQ-8 (preferred-floor adherence) is answerable from current Firestore data but a chart still needs to be added to a visible screen. If the rubric requires every BQ to already have a UI surface, swap BQ-8 for a `Profile.view.swift`-surfaced variant or wire it to `ReportsView` in a follow-up PR.

**Things explicitly NOT included.** No `actor`-based state, no `OperationQueue`, no `BGTaskScheduler`, no Keychain usage. The codebase is async/await + Combine + MainActor; Sprint 3 did not introduce any of those primitives.

**Snapshot reference.** This page reflects the state of `develop` plus the Sprint 3 caching/concurrency/eventual-connectivity bundle (PR #38) merged in.
