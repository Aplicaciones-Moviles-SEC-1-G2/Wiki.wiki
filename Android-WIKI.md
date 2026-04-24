

## Connectivity Scenarios and other items for the  iOS team 

| Feature | Scenario | Expected Response (UX/System) |
|--------|---------|------------------------------|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


## a. Features Delivered in Sprint 3                                                                                                                           
                                                                                                               
  - *(teammate feature here)* — [Teammate Name]                                                                                                                  
  - *(teammate feature here)* — [Teammate Name]                                                                                                                  
                                                                                                                                                                 
  ---                                                                                                                                                           

## b. Business Questions

| ID | Question | How | Owner |
|----|----------|-----|-------|
| *(BQ-X)* | *(question)* | *(how)* | [Teammate Name] |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
                                                                                                                                                                 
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


