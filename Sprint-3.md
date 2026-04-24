                                                                                                                                                                 
# Sprint 3 — SD Smart Parking   


***

* [iOS LINK](url)
* [Android LINK](url)
* [Ethics Video ](url)



***


## Connectivity Scenarios and other items for the  iOS team 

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


## a. Features Delivered in Sprint 3                                                                                                                           
   
  - NSCache-backed spot caching via `SpotCacheManager` — Juanes                                                                                                  
  - Parallel app launch data load using `withTaskGroup` — Juanes    
  - Offline action queue using `PendingActionsQueue` — Juanes                                                                                                    
  - `NetworkMonitor` shared across the whole app via `@EnvironmentObject` — Juanes                                                                               
  - Offline banners on `DashboardView`, `SpotsView`, `GerenteSummaryView`, and `MyHistoryView` — Juanes                                                          
  - Gemini API call skipped when offline in `GerenteSummaryView`, locally computed summary shown instead — Juanes                                                
  - `@AppStorage` for the biometric preference — Juanes                                                                                                          
  - BQ-ORG added to the analytics dashboard — Juanes                                                                                                             
  - *(teammate feature here)* — [Teammate Name]                                                                                                                  
  - *(teammate feature here)* — [Teammate Name]                                                                                                                  
                                                                                                                                                                 
  ---                                                                                                                                                           

## b. Business Questions

| ID | Question | How | Owner |
|----|----------|-----|-------|
| **BQ-ORG** | What share of parking demand comes from the Uniandes community vs external visitors? | Groups `vehicleRecords` by email domain; Uniandes vs all others shown as KPIs + doughnut chart | Juanes |
| **BQ-HOUR** | At what hours of the day is parking demand highest? | Buckets all `vehicleRecords` timestamps by hour of day; shows entries/exits per hour + peak hour KPI. Justifies NSCache pre-warm on launch via `withTaskGroup` | Juanes |
| **BQ-FLOOR** | Which floor concentrates the most events and longest average stay? | Groups `vehicleRecords` by `floor`; counts events and averages `durationHours`. Justifies keeping the busiest floor's cache entry in `SpotCacheManager` | Juanes |
| **BQ-RELIABILITY** | What percentage of plate readings require admin review due to low OCR confidence? | Uses `ocrConfidence` field per record (threshold < 0.75); shows high-confidence vs review-needed split + per-floor breakdown. Entries captured offline are still scored and synced back via the eventual connectivity queue — so this view is always complete | Juanes |
| *(BQ-X)* | *(question)* | *(how)* | [Teammate Name] |
                                                                                                                                                                 
  ---                                                               
                                                                                                                                                                 
  ## c. Eventual Connectivity Strategy                              
                                                  
  **NWPathMonitor + PendingActionsQueue + 5 protected views — Juanes**                                                                                           
   
  Used **NWPathMonitor** from Apple's `Network` framework inside a new `NetworkMonitor` class. Publishes a single `isConnected: Bool` to the entire app via      
  `@EnvironmentObject`. Handler fires on a background queue and dispatches to `@MainActor` so SwiftUI updates safely.
                                                                                                                                                                 
  When offline, parking actions are rerouted through `addRecord(isOffline: true)`, saved to `PendingActionsQueue` (JSON file in Documents folder). On reconnect, 
  `ContentView` detects the change via `.onChange(of: networkMonitor.isConnected)` and calls `syncPendingActions()` to replay everything to Firestore.
                                                                                                                                                                 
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
                                                                                                                                                                 
  *(teammate strategy here)* — [Teammate Name]                                                                                                                   
                                                                                                                                                                 
  ---                                                               
                                                  
  ## d. Local Storage Strategy

  **UserDefaults + FileManager JSON — Juanes**                                                                                                                   
   
  **UserDefaults via `@AppStorage`**                                                                                                                             
  Stores the `biometricsEnabled` boolean. Syncs to `UserDefaults.standard` automatically. Survives app kills and reboots. Used in `AuthViewModel` to decide
  between soft logout (keep session, show Face ID) and hard logout.                                                                                              
   
  **FileManager JSON — `PendingActionsQueue.swift`**                                                                                                             
  Stores offline parking actions (plate, floor, spot, timestamp, action type) in `Documents/pending_actions.json`. Every write uses `.atomic` — writes to a temp
  file first and renames it, so a crash mid-write never corrupts the file. Drains automatically when connectivity is restored.                                   
                                                                    
  | Mechanism | What | Survives app kill? | Owner |                                                                                                              
  |---|---|---|---|                                                 
  | `@AppStorage` | `biometricsEnabled` | Yes | Juanes |                                                                                                         
  | FileManager JSON | Pending offline actions | Yes — syncs to Firestore on reconnect | Juanes |
  | NSCache | Parking spots by floor | No — RAM only | Juanes |                                                                                                  
  | *(teammate mechanism)* | *(what)* | *(yes/no)* | [Teammate Name] |                                                                                           
                                                                                                                                                                 
  ---                                                                                                                                                            
                                                                                                                                                                 
  ## e. Multi-threading Strategy                                    
                                                  
  **withTaskGroup + MainActor — Juanes**                                                                                                                         
   
  `loadInitialDataParallel()` inside `ParkingViewModel` uses `withTaskGroup` to fire two Firestore fetches simultaneously on background threads. The group       
  suspends until both finish, then `MainActor.run` pushes `isLoading = false` to the main thread.
                                                                                                                                                                 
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
  | *(teammate pattern)* | *(where)* | *(purpose)* | [Teammate Name] |                                                                                           
                                                                                                                                                                 
  ---                                                                                                                                                            
                                                                                                                                                                 
  ## f. Caching Strategy                                            
                                                  
  **NSCache via SpotCacheManager — Juanes**

  `SpotCacheManager.swift` is a singleton backed by **NSCache**. Chosen over a plain dictionary because it is thread-safe by default (Firestore listener writes  
  from background, views read from main — no manual lock needed) and evicts entries automatically under memory pressure using an LRU-like policy.
                                                                                                                                                                 
  Spots are stored grouped by floor (`"floor_1"`, `"floor_2"`, etc.) with:                                                                                       
  - `countLimit = 500` — caps at 5 floors × ~100 spots max
  - `totalCostLimit = 2 MB` — each spot costs `1 KB` at write time so the OS enforces the budget precisely                                                       
                                                                                                                                                                 
  Cache is filled in two moments:                 
  1. **App launch** — `prewarmSpotsCache()` runs inside `withTaskGroup` before the listener fires                                                                
  2. **Live updates** — every Firestore snapshot is written to the cache immediately                                                                             
                                                  
  When offline the cache holds its last known state and all views keep rendering real data — no empty states, no loading spinners.                               
                                                                    
  *(teammate caching strategy here)* — [Teammate Name]                                                                                                           
                                                                    
  ---                                             


