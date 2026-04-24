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
  - UserRepository with Offline-First Architecture — Mateo                                                                                                                 
  - DiskPersistenceManager for Local Storage — Mateo
  - Structure Optimization via ArrayMap — Mateo
  - Offline car registration - Mateo
  - Multithreading with Swift Concurrency — Mateo                                                                                                                 
                                                                                                                                                                 
  ---                                                                                                                                                           

## b. Business Questions

| ID | Question | How | Owner |
|----|----------|-----|-------|
| **BQ-ORG** | What share of parking demand comes from the Uniandes community vs external visitors? | Groups `vehicleRecords` by email domain; Uniandes vs all others shown as KPIs + doughnut chart | Juanes |
| **BQ-HOUR** | At what hours of the day is parking demand highest? | Buckets all `vehicleRecords` timestamps by hour of day; shows entries/exits per hour + peak hour KPI. Justifies NSCache pre-warm on launch via `withTaskGroup` | Juanes |
| **BQ-FLOOR** | Which floor concentrates the most events and longest average stay? | Groups `vehicleRecords` by `floor`; counts events and averages `durationHours`. Justifies keeping the busiest floor's cache entry in `SpotCacheManager` | Juanes |
| **BQ-RELIABILITY** | What percentage of plate readings require admin review due to low OCR confidence? | Uses `ocrConfidence` field per record (threshold < 0.75); shows high-confidence vs review-needed split + per-floor breakdown. Entries captured offline are still scored and synced back via the eventual connectivity queue — so this view is always complete | Juanes |
| *(BQ-COST CAP)* | How much of the cars in the SD Building reach the cost cap? | Gets info from firestore|Mateo|
| *(BQ-AVG Cost)* | What is the average payment by each car? | Gets info from firestore, then uses logic to calculate the averages|Mateo|


                                                                                                                                                                 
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
                                                                                                                                                                 
 Local Persistence + Async Sync Engine + ArrayMap & Security — Mateo

Implemented a robust Local-First data layer using DiskPersistenceManager to handle user profiles and car data. Leveraged JSONEncoder/Decoder to persist models to the device’s Documents folder, fulfilling the Local Storage (Archivos Locales) strategy.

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
  | `AddCarSheet` | Lets the user create the car, creates an asynchronous task to push de car into de firebase when there is connection |                                                       
  | `SDNavigationView` | Banner "Last known location - offline mode" |                                       
  | `AIREcommendation` | Hard coded recommendation, gives a message despite not having the real AI recommendation |                                                                                                              
                                                                                                                                                                 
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

**ArrayMap + LRU Action Queue — Mateo**

To complement the global spot cache, I implemented a high-performance ArrayMap structure within the User model to manage vehicles. Unlike a standard dictionary, the ArrayMap maintains keys in a sorted array, enabling Binary Search (O(logn)) for rapid retrieval of car plates. This strategy ensures that even with a large number of registered vehicles, the UI remains responsive during local lookups.

Additionally, the UserRepository employs an LRU (Least Recently Used) policy for the pending_sync.json file. By capping the queue at 20 actions and discarding the oldest un-synced operations during extended offline periods, the system prevents disk fragmentation and ensures that the most recent user intent is prioritized once connectivity is restored.

Key Technical Decisions:

ArrayMap Optimization: Chosen for vehicle management to provide a sorted, memory-efficient collection that outperforms hash-based maps for small-to-medium datasets typical in user profiles.

Queue Throttling: The LRU logic ensures the pending_sync.json remains under 50 KB, maintaining fast I/O speeds for every write operation.

Thread Safety: All cache writes are dispatched to a background context, while read results are published to the MainActor to drive the UI.                               
                                                                    
  *(teammate caching strategy here)* — [Teammate Name]                                                                                                           
                                                                    
  ---                                             