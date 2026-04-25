

## Connectivity Scenarios and other items for the  Android team 

| Feature | Scenario | Expected Response (UX/System) |
|--------|---------|------------------------------|
| Occupancy Predictor | Recommendation attempt while being offline | When the user attempts to access the Occupancy Predictor while offline, the app should detect the lack of connectivity and immediately fall back to the cached prediction stored in memory from the last successful API call. Instead of showing an error message or a blank state, the app displays the most recently cached prediction — including the predicted availability percentage, the recommended parking time, the confidence level, and the AI reasoning — along with a subtle indicator informing the user that the data shown corresponds to the last available prediction and may not reflect current conditions. This ensures the user still receives a meaningful and useful response even without an active internet connection, preserving a smooth and uninterrupted experience. |
| Occupancy Predictor | Recommendation attempt while being offline | When the user attempts to access the Occupancy Predictor while offline, the app should detect the lack of connectivity and immediately fall back to the cached prediction stored in memory from the last successful API call. Instead of showing an error message or a blank state, the app displays the most recently cached prediction — including the predicted availability percentage, the recommended parking time, the confidence level, and the AI reasoning — along with a subtle indicator informing the user that the data shown corresponds to the last available prediction and may not reflect current conditions. This ensures the user still receives a meaningful and useful response even without an active internet connection, preserving a smooth and uninterrupted experience. |
| Firebase Database Connection | Device goes offline while browsing the Details Screen | The app detects the loss of connectivity in real time via `networkStateFlow` and immediately switches to serving parking spot data from the Firestore local disk cache. The UI displays an offline banner reading "Showing data from [last update]", where the timestamp reflects the last confirmed server synchronization stored in `SharedPreferences`. The refresh button becomes translucent and non-interactive, preventing futile server calls. No crash or error state is shown — the user continues browsing the last known parking lot state seamlessly. |
| Firebase Database Connection | User regains connectivity after an offline session | The `networkStateFlow` emits `true` and the UI reacts instantly: the offline banner disappears, and the refresh button becomes fully opaque and interactive again. Firestore's `addSnapshotListener` delivers a new server snapshot (`isFromCache = false`), updating the parking data and persisting the new `last_server_update` timestamp to `SharedPreferences`. |
| Authentication — Email & Password | Login attempt while offline with credentials saved within the last 7 days | The app detects the lack of connectivity via `isOnline()` and routes the login through `handleOfflineLogin`. The entered email and password are compared locally against the values stored in `EncryptedSharedPreferences` (AES-256-GCM). If they match and the `last_firebase_validation` timestamp is less than 7 days old, the login succeeds and the user is navigated to the Home Screen. An offline banner is shown on the Login Screen informing the user they are operating in offline mode. |
| Authentication — Email & Password | Login attempt while offline with credentials older than 7 days | The local validation in `validateOfflineCredentials()` detects that the `last_firebase_validation` timestamp exceeds the 7-day threshold. The login is blocked and the user is informed that a network connection is required to re-validate their credentials with Firebase. No navigation occurs until connectivity is restored. |
| Authentication — Fingerprint | Fingerprint login attempt while offline | The Android system performs the biometric verification locally on-device. If the fingerprint scan succeeds, the app routes through `handleOfflineLogin` using the credentials already saved in `EncryptedSharedPreferences`, applying the same 7-day policy as email/password offline login. If the saved credentials are still within the valid window, the user is logged in and navigated to the Home Screen without any server call. |
| Register Page | Attempt to navigate to the Register Page while offline | The app checks connectivity before allowing navigation from the Login Screen to the Register Page. If the device is offline, the transition is blocked entirely — the user cannot access the registration form. This prevents any attempt to create an account without a server connection, since account creation has no offline route. |
| Register Page | Connectivity is lost while the user is already on the Register Page and attempts to submit the form | When the user presses the submit button, the app performs a connectivity check via `networkMonitor.isOnline()`. If the device is offline at that moment, no data is sent and a warning is displayed informing the user that an internet connection is required to complete registration. The form data is preserved so the user does not lose their input. |
| Profile Page | User views their profile while offline | The Profile Page displays the user's information that was loaded during the last successful session. No live fetch is attempted while offline. The page does not show an error state — it simply renders the cached user data already in memory, providing a read-only view of the profile without any interactive features that require connectivity. |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


## a. Features Delivered in Sprint 3                                                                                                                           
                                                                                                               
  - (Smart Feature) AI Occupancy Predictor with Caching Strategy - Juan David
  - (Context Aware) Floor Recommendation based on daily occupancy average duration - Juan David
  - (External Service) Weather Estimator Card - Juan David
  - (Type 2 BQ - UX) Push notifications when new spots get free based on favorite driver hour - Juan David
  - (Sensor) Navigation Assistance to parking using Google Maps - Juan David
  - (External Service) Firebase database connection - David Santiago
  - (Authentication/External Service) Authentication using email and password. Validation with Firebase auth - David Santiago
  - (Authentication/External Service) Login with Fingerprint - David Santiago
  - (Authentication/External Service) Register Page/Profile Page - David Santiago
                                                                        
                                                                                                                                                                 
  ---                                                                                                                                                           

## b. Business Questions

| ID | Question | How | Owner |
|----|----------|-----|-------|
| BQ-PLATES | Which vehicle plates visit the parking most frequently, and what is their average parking duration? | Query the vehicle_records collection using the plate and durationHours attributes. Group records by plate, count total visits per plate, and calculate the average durationHours per plate. Filter only type = "exit" records to ensure duration data is valid. Visualize in a dashboard as a ranked bar chart showing top 10 most frequent plates alongside their average stay duration. | Juan |
| BQ-OCCUPANCY | What is the average parking occupancy percentage for each hour of the day? | Query the parking_occupancy_history collection using the hour and occupancyPercentage attributes. Group all records by hour and calculate the average occupancyPercentage for each hour. Visualize in a dashboard as a bar chart showing the average occupancy percentage per hour of the day. | Juan |
| BQ-DURATION | What is the average parking duration per floor? | Query the vehicle_records collection filtering only type = "exit" records, using the floor and durationHours attributes. Group records by floor and calculate the average durationHours per floor. Visualize in a dashboard as a bar chart showing the average parking duration for each floor. | Juan |
| BQ-USERS | What percentage of registered users have at least one entry record in the parking lot? | Query the vehicle_records collection filtering only type = "entry" records, using the ownerEmail attribute to count unique users who have visited the parking. Cross-reference with the total number of users in the users collection. Visualize in a dashboard as a donut chart showing the percentage of users who have used the parking versus those who have never visited. | Juan |
| BQ-SCREENS | Which are the most visited and used screens? | Query the screen_view event in Firebase Analytics. Group by the firebase_screen parameter to count total views per screen. Sort by frequency in descending order. Visualize in a dashboard as a bar chart showing the most active parts of the application. | David Santiago |
| BQ-LPR-CONFIDENCE | What is the mean confidence of the LPR System? | Query the lpr_recognition events or logs in Firestore/Analytics. Use the confidence_score attribute to calculate the global average. Visualize in a dashboard as a gauge chart to monitor the overall accuracy of the license plate recognition system.| David Santiago |

                                                                                                                                                                 
  ---                                                               
                                                                                                                                                                 
  ## c. Eventual Connectivity Strategy                                                                                                            
                                                                                                                                                                 
  ### In-Memory Cache + Offline Graceful Degradation — Juan

Implemented an in-memory caching strategy inside OccupancyRepository using the Singleton pattern to ensure a single shared cache instance across the entire app. The cache stores the last successful AI prediction returned by Claude, along with the hour it was generated for and the timestamp of when it was obtained. Before making any API call, the system validates three conditions: whether a cached prediction exists, whether it matches the requested hour, and whether it was obtained less than 30 minutes ago.

When offline, the app skips the Claude API call entirely and falls back to the cached prediction stored in memory from the last successful connection. No error is thrown to the user — instead, the last known prediction is served instantly, preserving a smooth and uninterrupted experience.

Cache flow: User opens HomeScreen → predictWithAI() called → isCacheValid() check → Cache hit: return cached OccupancyPrediction instantly → Cache miss or offline: attempt Claude API call → On success: update cache → On failure/offline: serve last cached prediction if available

  ### Two protected views — Juan:

  | View | What happens offline |
  | OccupancyPredictorCard | Skips Claude API call. Shows last cached prediction with availability percentage, recommended time, confidence and AI reasoning. Cache valid for 30 minutes. |
  | HomeScreen - OccupancyPredictor | If no cache exists and device is offline, card shows "No Data Prediction Available" message instead of crashing or showing a broken state. |


### Autenticación (LoginScreen / AuthViewModel / AuthRepository) — David Santiago
#### Real-Time Connectivity Detection 

`NetworkMonitor` exposes two mechanisms to query network status: `isOnline()`, a point-in-time check used during ViewModel initialization and when the "Log In" button is pressed; and `networkStateFlow: Flow<Boolean>`, a reactive flow built on `callbackFlow` + `ConnectivityManager.NetworkCallback` that emits `true`/`false` whenever the device connects or disconnects. `LoginScreen` collects this via `collectAsState` and shows or hides the banner *"Offline mode. Using locally saved credentials."* in real-time, without requiring manual recomposition. The same flow is collected in `DetailsScreen`, reactively controlling both the refresh button opacity/interactivity and the offline banner visibility.

#### Encrypted Credentials for Offline Login 

Every successful online login (email/password or biometric) triggers `AuthRepository.saveCredentials()`, which persists the email, password, and a `last_firebase_validation` timestamp in `EncryptedSharedPreferences` (AES-256-GCM). When offline, `validateOfflineCredentials()` performs a local comparison under two conditions: the credentials match the saved ones, and the last remote validation timestamp is less than 7 days old. After this window expires, a network connection is required to force re-validation with Firebase. Registration always requires a connection — there is no offline route for creating new accounts.

Login flow: User presses "Log In" → `isOnline()` check → **Online + email/password:** `EmailAuthStrategy` → Firebase Auth → saves encrypted credentials → **Online + biometrics:** Fingerprint verified by Android → `BiometricAuthStrategy` → Firebase Auth with saved credentials → refreshes timestamp → **Offline + email/password:** `handleOfflineLogin` → local comparison against encrypted credentials (max. 7 days) → **Offline + biometrics:** Fingerprint verified by Android → if successful, `handleOfflineLogin` with saved credentials (same 7-day policy)

| Situation | Route |
|---|---|
| Online + email/password | `EmailAuthStrategy` → Firebase Auth → Saves encrypted credentials |
| Online + biometrics | Fingerprint verified by Android → `BiometricAuthStrategy` → Firebase Auth with saved credentials → Refreshes timestamp |
| Offline + email/password | `handleOfflineLogin` → Locally compares against encrypted credentials (max. 7 days) |
| Offline + biometrics | Fingerprint verified by Android → If successful, `handleOfflineLogin` with saved credentials (same 7-day policy) |

#### "Remember Me" with 30-Day Session 

`AuthRepository.saveRememberMePreferences()` saves the email and a `last_login_time` timestamp in `EncryptedSharedPreferences`. On app launch, `LoginScreen` runs a `LaunchedEffect` that reads the preferences and calls `checkAndAutoLogin()` → `shouldAutoLogin()`, which validates that "Remember Me" is active and that the time elapsed since the last login is less than `30L * 24 * 60 * 60 * 1000` ms (30 days, using `Long` to avoid `Int` overflow). If valid, it calls `refreshAutoLoginSession()` to renew the 30-day counter and navigates directly to `HOME` without displaying the login form. Logout calls `clearRememberMePreferences()` and `clearCredentials()` simultaneously, removing both auto-login capability and offline access from the device.

### Details Page (DetailsScreen / SharedDetailsViewModel / ParkingRepository) - David Santiago
#### Native Firestore Persistence (Local Disk)

In `MainActivity.onCreate()`, before any operation, Firestore is configured with:

```kotlin
FirebaseFirestoreSettings.Builder()
    .setPersistenceEnabled(true)
    .setCacheSizeBytes(FirebaseFirestoreSettings.CACHE_SIZE_UNLIMITED)
    .build()
```

This forces the Firestore SDK to save a copy of all queried documents to disk. With `CACHE_SIZE_UNLIMITED`, the cache is never evicted due to storage pressure, ensuring offline data is always available regardless of document size.

#### Data Origin Detection and Last Sync Timestamp — David Santiago

`ParkingRepository.getParkingSpotsWithSource()` uses `addSnapshotListener` and reads `snapshot.metadata.isFromCache` on every delivery. When `isFromCache == false` (server response), the current timestamp is persisted to plain `SharedPreferences` under `last_server_update`. The ViewModel exposes this field as `lastUpdate` to drive the *"Showing data from [last update]"* banner in the UI.

Data origin flow: First snapshot arrives → `isFromCache = true` (local disk) → `lastUpdate` loads persisted value from previous session → Second snapshot arrives → `isFromCache = false` (server) → `lastUpdate` updated to actual sync time → new timestamp persisted → **Offline:** only first snapshot (disk) arrives → `lastUpdate` pre-loaded from `last_server_update` in `SharedPreferences` → user sees when the last real sync occurred, not the current time

`SharedDetailsViewModel` loads `last_server_update` immediately in its `init` block, so the label is never empty — even before any Firestore snapshot arrives.

#### Manual Refresh with Source.SERVER — David Santiago

The refresh button in `DetailsScreen` is reactively controlled by `networkStateFlow`: it renders at `alpha = 0.4f` and is non-interactive when offline, and fully opaque and clickable when online. Pressing it calls `ParkingRepository.forceRefreshParkingSpots()`, which executes `.get(Source.SERVER)` — bypassing the local cache and going directly to Firestore. `lastUpdate` and `last_server_update` are only updated when the server responds successfully. If the call fails (e.g., no actual connection despite `isOnline` being true at the moment of the click), the state remains unchanged without crashing.

| View | What happens offline |
|---|---|
| `LoginScreen` | Shows *"Offline mode. Using locally saved credentials."* banner. Allows login via locally stored encrypted credentials (max. 7 days). Biometric offline login also supported under the same policy. |
| `DetailsScreen` | Shows *"Showing data from [last update]"* banner with the last real server sync time. Refresh button becomes translucent and non-interactive. Firestore disk cache serves the last known data seamlessly. |

                                                                                                                 
  *(teammate 3 strategy here)* — [Teammate Name]
                                                                                                                                                              
  ---                                                               
                                                  
  ## d. Local Storage Strategy       

### Secure Persistence for Authentication (`EncryptedSharedPreferences`) — David Santiago

This strategy handles all sensitive data required for the login and "Remember Me" features.

- **Technology:** `EncryptedSharedPreferences` utilizing the Android Keystore System.
- **Security Standard:** Employs AES-256-GCM encryption for both keys and values.
- **Purpose:**
  - **Offline Authentication:** Securely stores email and password locally to allow login validation when the Firebase server is unreachable.
  - **Session Management:** Persists "Remember Me" preferences and timestamps to manage a 30-day auto-login window.
  - **Biometric Support:** Acts as a secure vault for credentials that are only released to the `AuthRepository` after a successful fingerprint scan.

**Key Technical Decisions:** Utilizing `EncryptedSharedPreferences` with a 7-day re-validation policy.

- **Why Encrypted Storage?** Standard `SharedPreferences` stores data in plain XML. Since we need to persist the user's email and password to allow **Offline Login**, we chose the `Security` crypto library. This ensures that sensitive credentials are encrypted using **AES-256-GCM** and the keys are managed by the hardware-backed **Android Keystore**, preventing data theft even on rooted devices.
    
- **Why a 7-day TTL (Time-To-Live)?** To balance convenience and security. An indefinite offline login poses a security risk if an account is disabled on the server. By enforcing a `last_firebase_validation` check, we ensure the app eventually forces a handshake with Firebase to verify the account status.
    
- **Strategy Pattern for Auth:** We decoupled the logic into `AuthStrategy` classes (Email vs. Biometric). This allows the app to seamlessly switch between remote Firebase calls and local decryption logic based on the `NetworkMonitor` state.

### Eventual Connectivity for Data (`Firestore Native Persistence`) — David Santiago

This strategy is used to keep the parking spot information and the Details Screen informative even without an active internet connection.

- **Technology:** Firestore Disk Cache + standard `SharedPreferences` for metadata.
- **Mechanism:**
  - **Native Disk Persistence:** Configured at the application entry point to automatically mirror server documents to the local disk. A `CACHE_SIZE_UNLIMITED` policy is set to prevent data eviction.
  - **Metadata Tracking:** Uses a separate, plain `SharedPreferences` file to store the `last_server_update` timestamp.
- **Purpose:**
  - **Data Availability:** Provides immediate access to the last known state of the parking lot when the device is offline.
  - **Transparency:** Allows the UI to distinguish between "Live" and "Cached" data using the `isFromCache` metadata, displaying a clear "Last Update" label to the user so they know exactly how old the information is.

**Key Technical Decisions:** Leveraging Firestore Native Persistence combined with custom Metadata Tracking.

- **Why Firestore Persistence?** Instead of building a manual SQLite/Room database for a simple list of parking spots, we enabled Firestore’s native disk cache. This acts as our **Local Storage**, automatically mirroring server documents. Setting `CACHE_SIZE_UNLIMITED` ensures that data for frequently visited parking lots is never evicted due to storage pressure.
    
- **Why Custom Metadata (isFromCache)?** Users need to know if the data they are seeing is live or cached. By intercepting `snapshot.metadata.isFromCache`, we can trigger a reactive UI banner.
    
- **Why separate SharedPreferences for Timestamps?** While Firestore caches the data, it doesn't easily expose the _exact time_ of the last successful server sync in a way that survives app restarts effectively for our "Last Update" label. We decided to persist a `last_server_update` timestamp manually in a lightweight storage every time `isFromCache` is false. This ensures the user always sees a transparent record of data freshness, even when opening the app completely offline.                                                                            
                                                                                                                                                                 
  ---                                                                                                                                                            
                                                                                                                                                                 
  ## e. Multi-threading Strategy   

  *(teammate caching strategy here)* — [Teammate Name]                                 
                                                                                                                                                                                              
  ---                                                                                                                                                            
                                                                                                                                                                 
  ## f. Caching Strategy                                            
                                                     
  ### In-Memory Prediction Cache via OccupancyRepository Singleton — Juan

OccupancyRepository.kt is a Singleton backed by three in-memory variables: cachedPrediction, cacheTimestamp, and cachedHour. The Singleton pattern was chosen over a plain instance because it guarantees a single shared cache across all OccupancyPredictorViewModel instances — without it, each ViewModel would create its own repository with an empty cache, making the strategy completely ineffective.
Cache entries store the full OccupancyPrediction object returned by Claude, including predicted availability percentage, confidence, recommended time, and AI reasoning, along with the hour it was generated for and the exact millisecond it was cached.
Cache validation is handled by isCacheValid(), which enforces three simultaneous conditions:

**hasData — a prediction exists in memory**

**isSameHour** — the cached prediction matches the requested hour

**isNotExpired** — less than 30 minutes have elapsed since caching

Cache is filled in one moment:

**First successful Claude API call** — immediately after parsing Claude's JSON response, the prediction is written to the three cache variables before being returned to the ViewModel

When a cache hit occurs, the entire Firebase data fetching pipeline and Claude API call are bypassed entirely — no network requests, no coroutine overhead, instant response.

**Key Technical Decisions:**

**Singleton over instance:** Chosen to guarantee a single shared cache state across the app lifecycle. Without this, multiple ViewModel instances would each hold their own empty cache, defeating the purpose of the strategy entirely.

**Time-based expiration (30 min):** Chosen because AI predictions for a specific hour remain reasonably accurate within a 30-minute window. This balances prediction freshness with API cost reduction — avoiding redundant calls while ensuring the data doesn't become stale.

**Hour-based invalidation:** Beyond time expiration, the cache is also invalidated when the target hour changes. This ensures that as the clock advances, Claude is always consulted for the new hour rather than serving a prediction from a previous one.

**Thread Safety:** The Singleton is initialized using Kotlin's @Volatile annotation combined with a synchronized block, ensuring that even under concurrent access from multiple coroutines, only one instance is ever created and the cache variables are safely shared.                                                                                                          
                                                                    
  ---                                             


