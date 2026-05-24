# Wiki for the fourth and final sprint
### [IOS App Report](https://github.com/user-attachments/files/28186134/app_report_def.pdf)
### Ethics video link: https://youtu.be/To40AlgFemI
### IOS repo : https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking.git
### Android repo: https://github.com/Aplicaciones-Moviles-SEC-1-G2/kotlin-sd-smart-parking.git
---
### [Diego Specific Contributions](https://github.com/Aplicaciones-Moviles-SEC-1-G2/Wiki/wiki/Sprint-4-%E2%80%90-Diego-Benavides)
### [Juanes Specific Contributions](https://github.com/Aplicaciones-Moviles-SEC-1-G2/Wiki/wiki/Sprint-4-Juanes-Specific-Contributions)
---


# Value Proposition 

## What is SD Smart Parking?

SD Smart Parking is a mobile application that connects drivers and parking managers at the Universidad de los Andes SD Building. Drivers find and navigate to available spots in real time; managers register vehicles, monitor occupancy, and extract data-driven insights from the analytics dashboard.

---

## Value Proposition Statement

> **SD Smart Parking eliminates the hidden cost of parking uncertainty** — wasted fuel circling for spots, missed meetings caused by unknown wait times, and manual paper logs that lose data — by giving every stakeholder real-time visibility, personalised recommendations, and offline-resilient access to parking information.

---

## Value by Stakeholder

### For Drivers (Regular Users)

| Feature | Value Delivered |
|---------|----------------|
| Real-time spot availability | No wasted trips to full floors |
| Personalized floor recommendation | Spots matched to mobility needs |
| Trip Planner with cost estimation | Budget certainty before leaving home |
| AI Vehicle Scanner (auto-entry) | Sub-5-second entry — no paper tickets |
| My Parking Stats (Sprint 4) | Understand personal habits and spending |
| Cost Breakdown (Sprint 4) | Full financial transparency per month and per floor |
| My History (Sprint 4) | Audit every session with duration and cost |
| Floor Monitor (Sprint 4) | Cross-floor occupancy at a glance before choosing |
| Offline mode + cached data | App works in basement / low-signal areas |

### For Parking Managers (Gerentes)

| Feature | Value Delivered |
|---------|----------------|
| Real-time occupancy dashboard | No manual spot-counting rounds |
| AI Vehicle Scanner | Plate + brand + confidence logged automatically |
| Notifications (Mateo) | Alert when lot approaches capacity |
| Analytics dashboard (10 BQs) | Data-driven decisions on pricing, staffing, and capacity |
| BQ-WEEKDAY / BQ-SESSIONS / BQ-MONTHLY | Understand demand patterns by day, duration, and season |

---

## Revenue Model

| Stream | Mechanism | Data basis |
|--------|-----------|------------|
| **Per-hour parking fee** | COP $3,500/hr with a COP $16,000 daily cap enforced by `ParkingConfig.calculateFee` | Every exit record in Firestore |
| **Peak-hour premium** | Dynamic pricing during 7–11 AM peak window identified by BQ-4 and BQ-HOUR | `vehicleRecords.timestamp` hour distribution |
| **Flat-rate day pass** | Justified by BQ-SESSIONS: majority of sessions are under 2 hours — a flat-rate pass priced at COP $12,000 beats per-hour for short-stay users and improves lot utilisation | Session duration distribution |
| **Registered user subscription** | Monthly pass for Uniandes community (identified by `isRegistered` flag in BQ-ORG) | Registered vs. visitor split |
| **Capacity optimisation consulting** | BQ-FLOOR, BQ-MONTHLY, and BQ-RELIABILITY data packages sold to building management for infrastructure planning | Floor demand and monthly trends |

---

## Business Questions → Business Decisions

**Business Questions in Sprint 2**

| ID | Business Question | Type | Rationale / Sprint 2 Comment |
|----|-------------------|------|-------------------------------|
| BQ-1 | What is the probability that a user arriving at the SD building will find an available parking spot within 10 minutes? | Type 2 – User Experience | Implemented via the real-time occupancy dashboard. The app fetches live `parkingSpots` data from Firestore and displays current availability per floor, enabling users to assess their chances before arriving. |
| BQ-2 | What is the optimal departure window that maximizes a user's success of parking between 7–9 AM? | Type 2 – User Experience | Supported by logging parking spot state transitions in Firestore. Historical occupancy patterns can be computed via batch queries on the `parkingSpots` collection's timestamp-based snapshots. |
| BQ-3 | At what queue time threshold (>15 min) should the app recommend users to desist from driving to the SD building? | Type 2 – User Experience | Context-aware navigation computes real-time ETA and distance to destination. When combined with occupancy data, the app can trigger a desist recommendation if estimated wait exceeds the threshold. |
| BQ-4 | At what distance should dynamic queue alerts notify en-route users about congestion changes? | Type 2 – User Experience | The GPS-based navigation (CoreLocation on iOS, FusedLocationProvider on Android) continuously tracks user distance. Alerts can fire at configurable geofence radii based on this telemetry. |
| BQ-5 | What are the most and least used screens by average dwell time? | Type 5 – Multiple (Telemetry + UX) | Firebase Analytics screen_view events are captured on both platforms. Dwell time per screen is derivable from session data and used to optimize UI layout and feature discoverability. |
| BQ-6 | Are the displayed available spot counts and queue estimates accurate in real-time? | Type 5 – Multiple (Telemetry + Features) | Validated by comparing Firestore snapshot data against physical spot state. The Firestore `addSnapshotListener` (Android) and real-time observers (iOS) ensure the app reflects the latest backend state. |

**Business Questions in Sprint 3**
| ID | Business Question | Type | Rationale / Sprint 3 Comment |
|----|-------------------|------|-------------------------------|
| 7 | What share of parking demand comes from the Uniandes community vs external visitors? | Community Analytics | Groups `vehicleRecords` by email domain; Uniandes vs external visitors displayed as KPIs and doughnut chart. |
| 8 | At what hours of the day is parking demand highest? | Demand Analytics | Buckets `vehicleRecords` timestamps by hour; shows entries/exits per hour and peak-hour KPIs. Justifies NSCache pre-warm using `withTaskGroup`. |
| 9 | Which floor concentrates the most events and longest average stay? | Occupancy Analytics | Groups `vehicleRecords` by `floor`; counts events and averages `durationHours`. Supports cache prioritization in `SpotCacheManager`. |
| 10 | What percentage of plate readings require admin review due to low OCR confidence? | OCR / Validation Analytics | Uses `ocrConfidence` values (< 0.75 threshold); displays high-confidence vs review-needed records with per-floor breakdowns. |
| 11 | How much of the cars in the SD Building reach the cost cap? | Financial Analytics | Retrieves parking payment cap information directly from Firestore. |
| 12 | What is the average payment by each car? | Financial Analytics | Uses Firestore payment data and calculates average payments per vehicle. |
| 13 | How well does the historic peak/valley label on the dashboard banner match the actual entry volume that hour? | Predictive Analytics | Compares `HistoricDemandSchedule` runtime classification against empirical Z-score demand distributions by hour. |
| 14 | Of drivers who set a `preferredFloor`, what fraction actually park on that floor? | Personalization Analytics | Joins user preferences with parking entry records to validate recommendation accuracy in `ParkingViewModel`. |
| 15 | Are `hitDailyCap` overstays clustered in peak hours? | Behavioral Analytics | Groups overstays by demand level (`peak`, `valley`, `normal`) and measures cap concentration trends. |

**Business Questions in Sprint 3 - Android**
| ID | Question | How | Owner |
|----|----------|-----|-------|
| BQ-PLATES | Which vehicle plates visit the parking most frequently, and what is their average parking duration? | Query the `vehicle_records` collection using the `plate` and `durationHours` attributes. Group records by plate, count total visits per plate, and calculate the average `durationHours` per plate. Filter only `type = "exit"` records to ensure duration data is valid. Visualize in a dashboard as a ranked bar chart showing top 10 most frequent plates alongside their average stay duration. | Juan |
| BQ-OCCUPANCY | What is the average parking occupancy percentage for each hour of the day? | Query the `parking_occupancy_history` collection using the `hour` and `occupancyPercentage` attributes. Group all records by hour and calculate the average `occupancyPercentage` for each hour. Visualize in a dashboard as a bar chart showing the average occupancy percentage per hour of the day. | Juan |
| BQ-DURATION | What is the average parking duration per floor? | Query the `vehicle_records` collection filtering only `type = "exit"` records, using the `floor` and `durationHours` attributes. Group records by floor and calculate the average `durationHours` per floor. Visualize in a dashboard as a bar chart showing the average parking duration for each floor. | Juan |
| BQ-USERS | What percentage of registered users have at least one entry record in the parking lot? | Query the `vehicle_records` collection filtering only `type = "entry"` records, using the `ownerEmail` attribute to count unique users who have visited the parking. Cross-reference with the total number of users in the `users` collection. Visualize in a dashboard as a donut chart showing the percentage of users who have used the parking versus those who have never visited. | Juan |
| BQ-SCREENS | Which are the most visited and used screens? | Query the `screen_view` event in Firebase Analytics. Group by the `firebase_screen` parameter to count total views per screen. Sort by frequency in descending order. Visualize in a dashboard as a bar chart showing the most active parts of the application. | David Santiago |
| BQ-LPR-CONFIDENCE | What is the mean confidence of the LPR System? | Query the `lpr_recognition` events or logs in Firestore/Analytics. Use the `confidence_score` attribute to calculate the global average. Visualize in a dashboard as a gauge chart to monitor the overall accuracy of the license plate recognition system. | David Santiago |

**Business Questions in Sprint 4**
| ID | Business Question | Type | Rationale / Sprint 4 Comment |
|----|-------------------|------|-------------------------------|
| 16 | How accurately does the AI occupancy predictor estimate real parking availability during peak hours? | AI Prediction Analytics | Compares predicted occupancy values against actual live occupancy snapshots and calculates prediction error percentages during high-demand intervals. |
| 17 | What percentage of users follow the recommended parking floor generated by the recommendation engine? | Recommendation Analytics | Tracks user navigation outcomes after receiving a floor recommendation and validates the effectiveness of personalized parking suggestions. |
| 18 | How often do users receive threshold notifications before the parking reaches full capacity? | Notification Effectiveness Analytics | Measures the timing difference between notification dispatch and full occupancy events to evaluate proactive alert usefulness. |
| 19 | Which weather conditions correlate with the highest parking occupancy rates? | External Service Analytics | Combines Weather API conditions with occupancy records to identify trends between rain, temperature, and parking demand. |
| 20 | What is the average time users spend searching for parking after entering the SD Building? | User Experience Analytics | Estimates parking search duration using entry timestamps and parking assignment events to evaluate navigation efficiency. |
| 21 | How frequently do basement connectivity interruptions occur during peak traffic periods? | Connectivity Analytics | Uses `NWPathMonitor` interruption logs to measure offline transitions and determine whether high traffic correlates with connectivity loss. |
| 22 | Which parking spots have the highest turnover rate during the day? | Spot Utilization Analytics | Counts occupancy changes per parking spot and identifies the most dynamically used locations in the building. |
| 23 | What percentage of occupancy updates are successfully recovered after offline synchronization? | Offline Recovery Analytics | Measures the success rate of cached offline events being synchronized back to Firebase after connectivity restoration. |
| 24 | Are users more likely to park on lower floors during high occupancy scenarios? | Behavioral Analytics | Analyzes parking floor selection patterns during low-availability periods to identify driver behavior trends. |
| 25 | How much faster is parking assignment when using navigation assistance compared to manual searching? | Navigation Efficiency Analytics | Compares average parking search duration between users who enabled Google Maps guidance and users who did not. |
| 26 | How much total alternative parking capacity is available near the SD Building when it is full? | User Experience / Benefits from Data (Type 2/4) | Aggregates `approximateCapacity` across all documents in the `nearbyParking` Firestore collection and compares against live SD Building occupancy from `parkingSpots`. Surfaces total alternative capacity during high-demand periods to inform overflow management decisions. Owner: David Santiago. |
| 27 | How are nearby parking alternatives distributed by walking distance from the SD Building? | User Experience / Benefits from Data (Type 2/4) | Classifies each `nearbyParking` document into distance buckets (< 400 m, 400–800 m, > 800 m) using the Haversine formula from the SD Building reference coordinates (`lat: 4.60145, lng: -74.06617`). Identifies which alternatives are reachable on foot in under 5 minutes. Owner: David Santiago. |
| 28 | Which nearby parking alternative offers the best capacity-to-distance ratio from the SD Building? | Benefits from Data (Type 4) | Computes an efficiency index (`approximateCapacity / distanceMeters`) for each document in the `nearbyParking` collection to rank alternatives by how much capacity they offer per meter of displacement. Supports a data-driven recommendation when the SD Building is at full capacity. Owner: David Santiago. |
| 29 | Which nearby parking alternatives do users most frequently navigate to when looking for a spot? | App Telemetry / New Features (Type 1/3) | Reads from the `navigation_events` Firestore collection, populated each time a user taps "How to get there" in the NearbyParking screen. Groups by `parkingId` to rank alternatives by navigation frequency. Includes breakdown by `dataSource` (FRESH / CACHE / LOCAL_STORAGE) and `isOffline` flag to understand usage patterns under connectivity loss. Owner: David Santiago. |
| 30 | What fraction of plates searched via Bulk Plate Lookup resolve to at least one `vehicleRecord`? *(Diego BQ-10 — Operations Analytics)* | Operations Analytics | Aggregates results of `BulkPlateLookupViewModel.resultsByPlate` per Gerente session. A low hit ratio surfaces upstream OCR drift or stale paper-based plate lists. Surfaces in the manager analytics dashboard alongside BQ-RELIABILITY. Owner: Diego Benavides. |
| 31 | What fraction of bulk-lookup result sets are served from the two-layer cache vs. from a fresh Firestore query? *(Diego BQ-11 — Performance / Cost Analytics)* | Performance / Cost Analytics | Counts the ratio of `BulkPlateLookupViewModel.cachedPlates` to total rendered plates per session. Directly measures the effectiveness of the `NSCache + KeyValueStore` two-layer cache (PR #91) and translates to Firestore-read dollar savings. Owner: Diego Benavides. |
| 32 | Which fraction of total `vehicleRecords` belongs to the top-10 most-pinned plates? *(Diego BQ-12 — Behavioral Analytics)* | Behavioral Analytics | Cross-references the local `PinnedPlatesViewModel` store (`diego.pinned-plates`) with `vehicleRecords` by plate. A high concentration motivates a future dedicated "Watchlist" UI. Owner: Diego Benavides. |

| ID | Question | How | Owner |
|----|----------|-----|-------|
| BQ-COST | What is the average amount spent per user and which users exceed the daily cap most frequently? | Query the vehicleRecords collection filtering only type = "exit" records, using the ownerEmail and durationHours attributes. Group records by ownerEmail, calculate the total amount spent per user (durationHours × $3,000 COP), the average cost per session, and count how many sessions exceeded the 5.67h daily cap threshold. Visualize in a dashboard as a ranked bar chart showing the top 10 highest-spending users alongside their daily cap hit rate. | Juan |
| BQ-FLOORS | Which parking floor has the highest average occupancy duration and how does it vary by day of the week? | Query the vehicleRecords collection filtering only type = "exit" records, using the floor, durationHours, and timestamp attributes. Group records by floor and day of week extracted from timestamp, and calculate the average durationHours per floor per day. Visualize in a dashboard as a heatmap where rows represent floors and columns represent days of the week, with color intensity indicating average duration. | Juan |
| BQ-SESSIONS | What is the distribution of parking session durations across all users and what percentage fall under 1 hour, between 1–3 hours, and above 3 hours? | Query the vehicleRecords collection filtering only type = "exit" records, using the durationHours attribute. Classify each record into three duration buckets: under 1 hour, between 1 and 3 hours, and above 3 hours. Count the total records in each bucket and calculate the percentage each bucket represents out of all sessions. Visualize in a dashboard as a donut chart showing the proportion of each duration range across all parking sessions. | Juan |
| BQ-PEAK | What are the peak entry hours of the parking lot and how has monthly traffic volume evolved over time? | Query the vehicleRecords collection filtering only type = "entry" records, using the timestamp attribute. Extract the hour of day and the month-year from each timestamp. Group records by hour to identify peak entry hours, and separately group by month-year to compute total monthly entry volume. Visualize in a dashboard with two charts: a bar chart of average entries per hour of day, and a line chart showing total monthly entries over time to identify traffic growth or decline trends. | Juan |


| BQ | Insight | Business Decision |
|----|---------|------------------|
| BQ-3 (S2) | Which floor has most available spots | Direct drivers to underused floors, reduce congestion |
| BQ-4 (S2) | Peak demand 7–11 AM | Apply peak surcharge in that window |
| BQ-ORG (S3) | Visitor vs. registered split | Price registered passes below visitor rates to incentivise subscription |
| BQ-SESSIONS (S4) | Most sessions are under 2 h | Introduce flat-rate short-stay product |
| BQ-WEEKDAY (S4) | Busiest days by avg duration | Increase staffing and enforcement on those days |
| BQ-MONTHLY (S4) | Seasonal volume trend | Plan capacity upgrades for peak months |
| BQ-RELIABILITY (S3) | OCR confidence distribution | Decide when to retrain AI scanner vs. add manual review |

---

## Collected Data Supporting the Proposition

Every `vehicleRecord` in Firestore captures: `plate`, `type` (entry/exit), `timestamp`, `floor`, `durationHours`, `hitDailyCap`, `isRegistered`, `ocrConfidence`. This dataset directly powers all 10 BQs and the personal analytics features. The richer the dataset, the more accurate the demand forecasting and the stronger the case for dynamic pricing.

---

# MICRO-OPTIMIZATIONS - Android OS (Kotlin)

[[MICRO OPTIMIZATIONS ANDROID OS KOTLIN]]

# MICRO-OPTIMIZATIONS - Ios

- [Juan Esteban Jimenez Benavides](https://github.com/Aplicaciones-Moviles-SEC-1-G2/Wiki/wiki/Micro%E2%80%90Optimization-%E2%80%94-Juan-Esteban-Jim%C3%A9nez-(Juanes))
- [Diego Benavides — Sprint 4 contribution (full page)](https://github.com/Aplicaciones-Moviles-SEC-1-G2/Wiki/wiki/Sprint-4-%E2%80%90-Diego-Benavides) — five profiling-driven micro-optimizations (Equatable diff-guard, precomputed floor indices, listener-leak cleanup, AI-scan off-MainActor, single reused `VNRecognizeTextRequest`), each with `xctrace` before/after evidence (PR [#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93)).

---

# Features implemented

---

### Features implemented for Sprint 2

#### iOS Platform (Swift / SwiftUI)

| # | Feature | Key Files | Description |
|---|---------|-----------|-------------|
| 1 | **Email/Password Authentication** | `AuthViewModel.swift`, `LoginView.swift`, `RegistrationView.swift` | Users can register and sign in with email and password via Firebase Auth. Form validation and error handling included. |
| 2 | **Google Sign-In** | `AuthViewModel.swift`, `LoginView.swift` | OAuth 2.0 flow using Google Identity SDK. Token exchange with Firebase Auth for unified session management. |
| 3 | **Biometric Authentication (Face ID / Touch ID)** | `AuthViewModel.swift`, `BiometricLockView.swift` | Uses `LocalAuthentication` framework to evaluate biometric policy. Supports soft logout (biometric lock screen) and full logout. Automatically triggers Face ID on appear. |
| 4 | **QR Code Spot Scanner** | `QRScannerView.swift`, `SpotQRSheet.swift` | Uses `AVFoundation` camera to scan QR codes on parking spots. Validates scanned code against expected spot identifier and confirms reservation. |
| 5 | **Real-time Parking Availability** | `ParkingViewModel.swift`, `SpotsView.swift`, `SpotCard.swift` | Displays parking spots by floor with real-time occupied/available status from Firestore. |
| 6 | **Active GPS Navigation** | `NavigationManager.swift`, `ActiveNavigationView.swift`, `SDNavigationView.swift` | `CLLocationManager` tracks user position and calculates ETA/distance to SD building. Route displayed on Apple Maps with auto-recalculation every 50m. |
| 7 | **Google Maps & Apple Maps Integration** | `GoogleMapsView.swift`, `AppleMapsView.swift` | Users can open navigation in either Google Maps or Apple Maps to get turn-by-turn directions. |
| 8 | **Role-based Dashboard** | `ContentView.swift`, `GerenteTabView.swift`, `UsuarioTabView.swift` | Manager and driver users see entirely different tab structures after login based on their Firestore role. |
| 9 | **Manager: Vehicle Records** | `RegistroVehiculosView.swift`, `CreateRecordView.swift`, `RecordDetailView.swift` | Managers can create entry/exit records for vehicles with OCR confidence scoring. Records list with detail view. |
| 10 | **Manager: Reports Dashboard** | `ReportsView.swift`, `GerenteSummaryView.swift` | Occupancy summary, usage trends, and aggregated analytics for parking administrators. |
| 11 | **Manager: Parking Configuration** | `ConfigurationView.swift`, `ParkingConfig.swift` | Configure number of floors, spots per floor, hourly rates, and building metadata. Saved to Firestore `config/parking`. |
| 12 | **User Profile Management** | `Profile.view.swift`, `EditProfileView.swift` | View and edit user name and email. Changes persisted to Firestore. |
| 13 | **Vehicle (Car) Management** | `CarsView.swift`, `Car.swift` | Add, view, and manage registered vehicles (plate number + name). Stored in user's Firestore document. |
| 14 | **Driver Dashboard** | `DashboardView.swift`, `CollapsibleHeader.swift`, `StaticHeader.swift` | Collapsible-header dashboard showing parking status summary and quick navigation actions. |

#### Android Platform (Kotlin / Jetpack Compose)

| # | Feature | Key Files | Description |
|---|---------|-----------|-------------|
| 1 | **Email/Password Authentication** | `LoginScreen.kt`, `RegisterScreen.kt`, Firebase Auth integration | Users register with expanded form (phone, vehicle details, role) and sign in. Loading states and error handling. |
| 2 | **Firebase Firestore Integration** | `ParkingRepository.kt`, `ParkingData.kt` | Real-time parking data from Firestore with snapshot listeners. Repository pattern abstracts all database operations. |
| 3 | **Compass Navigation (Sensor)** | `NavigationViewModel.kt`, `CompassArrow.kt`, `NavigationScreen.kt` | Uses accelerometer + magnetometer sensors to compute device bearing. Animated compass arrow points toward SD building. Displays real-time bearing (0–360°), distance, and current location. |
| 4 | **GPS Location Tracking** | `LocationManager.kt`, `NavigationViewModel.kt` | `FusedLocationProviderClient` obtains real-time location. Distance to destination calculated using haversine formula. |
| 5 | **Google Maps Integration** | `MapsHelper.kt`, `NavigationScreen.kt` | "Start Trip" button opens Google Maps with pre-configured route to SD building parking. |
| 6 | **Parking Spot Visualization** | `HomeScreen.kt`, `ParkingCard.kt`, `FloorCard.kt`, `DetailsScreen.kt` | Home screen shows parking status cards. Detail screen shows floor-by-floor spot availability with progress indicators. |
| 7 | **User Profile** | `ProfileScreen.kt`, `UserProfile` model | Display and manage user profile data stored in Firestore. |
| 8 | **Parking History** | `HistoryScreen.kt`, `HistoryItem.kt` | View past parking sessions with entry/exit times, durations, and spot details. |
| 9 | **UI Component Library** | `CustomButton.kt`, `ProgressIndicator.kt`, `StatusBadge.kt`, `BottomNavigationBar.kt` | Reusable Material Design 3 components with consistent theming across all screens. |

### Features implemented for Sprint 3

#### iOS Platform (Swift / SwiftUI)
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

#### Android Platform (Kotlin / Jetpack Compose)

| Category | Feature | Responsible |
|---|---|---|
| Smart Feature | AI Occupancy Predictor with Caching Strategy | Juan David |
| Context Aware | Floor Recommendation based on Daily Occupancy Average Duration | Juan David |
| External Service | Weather Estimator Card | Juan David |
| Type 2 BQ - UX | Push Notifications When New Spots Get Free Based on Favorite Driver Hour | Juan David |
| Sensor | Navigation Assistance to Parking Using Google Maps | Juan David |
| External Service | Firebase Database Connection | David Santiago |
| Authentication / External Service | Authentication Using Email and Password Validation with Firebase Auth | David Santiago |
| Authentication / External Service | Login with Fingerprint | David Santiago |
| Authentication / External Service | Register Page / Profile Page | David Santiago |

### Features implemented for Sprint 4 (Developed better in further in the Sprint 4 Wiki)
### (Implemented for for Android and IOS)

| Feature | Category | Description | Core Technologies | Technical Highlights |
|---|---|---|---|---|
| Parking Occupancy Threshold Notifications (Mateo) | Smart Notifications / UX | Sends local notifications when the parking occupancy reaches a user-defined threshold. Supports offline operation and cached parking state recovery during connectivity loss. | `UserNotifications`, `NWPathMonitor`, `UserDefaults`, `NSCache` | Dynamic threshold configuration, offline notification support, background connectivity monitoring, cached occupancy evaluation |
Smart Occupancy & Connectivity Alerts (Lex) | Smart Notifications / UX | Sends high-priority local notifications when parking availability falls below a custom threshold. Includes "Basement Mode" alerts that trigger automatically upon losing internet coverage, displaying the last known cached occupancy. | `NotificationManager`, `ConnectivityManager`, `SharedPreferences`, `StateFlow` | Persistent dynamic threshold (1-100), offline notification support via local cache synchronization and background network callback monitoring |
| User Parking History Statistics | Analytics / Personalized Insights | Displays personalized parking usage statistics including visit frequency, preferred floors, average parking duration, and payment history trends. | Firebase Firestore, Local Cache, Coroutines / GCD, Relational Storage | Real-time analytics aggregation, cached historical queries, asynchronous statistics computation, personalized dashboard insights |
| Nearby Parking (Santiago) | Alternative Parking Discovery / Offline Resilience | Displays a sorted list of alternative parking lots near the SD Building when the main parking is at high occupancy (≥ 70%). Supports full offline operation through a three-tier data chain and provides turn-by-turn navigation via Google Maps. | Firebase Firestore, `LruCache`, `SharedPreferences`, Kotlin Coroutines, `NetworkMonitor`, Google Maps Intent | Parallel coroutines for network fetch and distance computation, in-memory LRU cache with TTL, persistent local storage across sessions, network-falling-back-to-cache connectivity strategy, analytics event logging per navigation tap |
| ParkingStats (Juan David) | Profile / Analytics | Displays a personalized parking statistics dashboard for the authenticated user, including total sessions, total time parked, total amount paid, average session duration, busiest day of the week, favourite floor, and a bar chart of average duration by day of week. Data is fetched from Firestore and served through a 3-layer local storage strategy. | Kotlin, Jetpack Compose, Firebase Firestore, Firebase Auth, Coroutines (Dispatchers.IO + Dispatchers.Default), LRU Cache, DataStore, JSON File, NetworkMonitor | 3-coroutine MVVM architecture (Main orchestrator → IO Firestore fetch → Default CPU computation). LRU Cache (TTL 1h, max 3 entries) as L1, DataStore as metadata layer, JSON file as offline fallback. withTimeoutOrNull(5_000L) prevents ANR in airplane mode. OfflineBanner shown when connectivity is lost. Micro-optimizations: reusable Calendar instance, indexed loops, ArrayMap for all day/floor maps, onCleared() lifecycle cleanup. |
| CostBreakdown (Juan David) | Profile / Analytics | Displays a personalized cost breakdown dashboard for the authenticated user, including all-time amount spent, average cost per session, percentage of sessions that hit the daily cap ($17,000 COP), monthly spending bar, and a bar chart of average cost by day of week sorted from highest to lowest. | Kotlin, Jetpack Compose, Firebase Firestore, Firebase Auth, Coroutines (Dispatchers.IO + Dispatchers.Default), LRU Cache (CostBreakdownCache singleton), Coil ImageLoader, NetworkMonitor | 3-coroutine MVVM architecture (Main orchestrator → IO Firestore fetch → Default CPU computation). CostBreakdownCache singleton with TTL 30min as L1 cache. Daily cap logic: $17,000 COP = 5.67h at $3,000/h rate. Coil ImageLoader configured with explicit memory cache (15% heap) and disk cache policy. withTimeoutOrNull(5_000L) prevents ANR in airplane mode. OfflineBanner shown when connectivity is lost. Micro-optimizations: reusable Calendar instance, class-level monthNames and dayOrder arrays, ArrayMap for all cost/spending maps, onCleared() lifecycle cleanup. |

# Technical Strategies

## Eventual Connectivity Strategies

| Strategy | Description |
|---|---|
| Connection Loss Notifications | The system detects connectivity interruptions using `NWPathMonitor` and immediately notifies the user when the application enters offline mode. |
| Offline Operational Warnings | Users continue receiving parking availability information even without internet access, but the app clearly indicates that the data may be outdated or cached. |
| Deferred Synchronization | Events generated while offline are temporarily stored locally and uploaded automatically once connectivity is restored. |
| Event Queueing | Parking updates, OCR detections, and analytics events are queued locally during offline periods to avoid data loss. |
| Background Reconnection Handling | A background synchronization process continuously waits for network recovery before retrying pending uploads. |
| Network Falling Back to Cache (Nearby Parking) | When Firestore is unreachable, the Nearby Parking feature falls back through a three-tier chain: in-memory LruCache (TTL 10 min) → SharedPreferences (persisted across sessions) → NoData error state. The ViewModel observes `NetworkMonitor.networkStateFlow` and automatically triggers a fresh Firestore fetch when connectivity is restored, with no user action required. |

| Name | Feature | Description | Owner |
|---|---|---|---|
| Eventual Connectivity Strategy | ParkingStats | Implemented a NetworkMonitor using ConnectivityManager.NetworkCallback that observes real-time connectivity changes and exposes a StateFlow<Boolean> consumed by the ParkingStats composable. When offline, an OfflineBanner is displayed with a message informing the user that stats are served from the last sync. The Firestore call is wrapped in withTimeoutOrNull(5_000L) to prevent indefinite suspension in airplane mode — after 5 seconds the timeout fires and the catch block serves the JSON file fallback. DataStore reads are executed on Dispatchers.IO to avoid blocking the Main thread during offline scenarios. If neither the JSON file nor DataStore has valid data, the error state is shown cleanly without crashing. When connectivity is restored, the next loadStats() call fetches fresh data from Firestore and updates all storage layers automatically. | Juan |
| Eventual Connectivity Strategy | CostBreakdown | Implemented the same NetworkMonitor pattern as ParkingStats, exposing a StateFlow<Boolean> that drives an OfflineBanner in the CostBreakdown composable with a message specific to cost data, informing the user that daily cap calculations and monthly totals reflect the last connected session. The Firestore call is wrapped in withTimeoutOrNull(5_000L) — on timeout, the catch block checks the LRU Cache for a still-valid entry (within 30 min TTL) and serves it if available, or shows the error state if the cache is empty. Unlike ParkingStats, CostBreakdown does not have a JSON file fallback — its offline resilience relies entirely on the LRU Cache TTL window. When connectivity is restored, a manual refresh via the top bar refresh button triggers loadCostBreakdown(), re-fetches from Firestore, recomputes all cost metrics, and repopulates the LRU Cache. | Juan |

---

# Caching Strategies

| Strategy | Description |
|---|---|
| LRU Cache (Least Recently Used) | Frequently accessed parking and analytics data remain cached while older unused entries are evicted automatically. |
| Array Maps | Lightweight array-based maps are used for optimized parking spot lookup and low-memory occupancy tracking. |
| `NSCache` | Used for temporary in-memory storage of parking snapshots, recommendations, and analytics results to improve runtime performance. |
| Picasso Image Caching | Image resources such as parking previews or profile pictures are cached locally to reduce network requests and improve loading speed. |
| Offline Snapshot Cache | The latest parking occupancy state is continuously cached to support underground/offline operation. |
| LruCache with TTL (Nearby Parking) | An `android.util.LruCache<String, Pair<List<NearbyParking>, Long>>` with a 10-minute TTL caches the nearby parking list in memory for the duration of the app session. Cache hits avoid Firestore calls entirely. The cache is invalidated automatically on TTL expiry and is cleared when the app process is killed, at which point SharedPreferences takes over as the persistence layer. |

| Name | Feature | Description | Owner |
|---|---|---|---|
| Caching Strategy | CostBreakdown | Implemented a singleton LRU Cache (CostBreakdownCache) as the primary caching layer for the CostBreakdown feature. The cache stores CostBreakdownStats objects keyed by user email with a TTL of 30 minutes, chosen to balance data freshness with Firestore call reduction. A Coil ImageLoader is configured explicitly in the ViewModel with a memory cache capped at 15% of available heap and disk cache enabled, providing offline access to profile images. On every loadCostBreakdown() call, the cache is checked first — on a hit, data is served instantly from memory with zero Firestore interaction; on a miss or TTL expiry, Firestore is queried, costs are computed, and the result is stored back in the cache. Cache entry size is tracked in kilobytes using Coil's built-in sizing mechanism. The onCleared() lifecycle method explicitly releases the user's cache entry when the ViewModel is destroyed. | Juan |
| Caching Strategy | ParkingStats | The LRU Cache layer described in the Local Storage Strategy also serves as the caching strategy for ParkingStats. The LruCache<String, ComputedStats> with max 3 entries acts as an in-memory cache keyed by user email, providing O(1) access to previously computed stats within the same session. Cache validity is determined by a TTL of 1 hour tracked via a companion lruTimestamps map. On a cache hit, the full ParkingStatsUIState is reconstructed from the cached ComputedStats object and pushed to the UI without triggering any coroutine on IO or Default dispatchers. The evictAll() method is called in onCleared() to release all cached entries when the ViewModel is destroyed, preventing memory leaks between user sessions on shared devices. | Juan |

---

# Local Storage Strategies

| Strategy | Description |
|---|---|
| Relational Database | Structured parking records and analytics data can be persisted locally using relational storage models. |
| Local Files | Temporary exports, cached reports, and offline assets are stored as local files within the device. |
| Preferences Storage | Lightweight user configuration values such as notification settings and preferred floors are stored locally. |
| `UserDefaults` | Used for fast key-value persistence of thresholds, onboarding state, and user preferences. |
| Offline Persistence | Critical operational data remains available even after app relaunch or temporary connectivity loss. |
| SharedPreferences (Nearby Parking) | The nearby parking list is serialized as a `JSONArray` string and persisted in `SharedPreferences` (`nearby_parking_prefs`) after every successful Firestore fetch. Unlike the LruCache which is lost when the process is killed, SharedPreferences survives app restarts, enabling the Nearby Parking screen to display data on cold starts with no network connection. The `distanceMeters` field is intentionally excluded from persistence and recalculated from coordinates on every load. |

| Name | Feature | Description | Owner |
|---|---|---|---|
| Local Storage Strategy | ParkingStats | Implemented a 3-layer local storage architecture providing instant access, persistence across sessions, and offline fallback. Layer 1 is an in-memory LRU Cache (android.util.LruCache, max 3 entries, TTL 1 hour) that serves stats in microseconds on repeat opens within the same session without any disk or network access. Layer 2 is DataStore (Jetpack), which persists metadata (last sync timestamp and cached user email) across app restarts, allowing the app to validate cache freshness without reading the full JSON file. Layer 3 is a local JSON file (parking_stats_backup.json) stored in context.filesDir that serializes the full ComputedStats object and serves as the offline fallback when the LRU is cold after an app restart. On each load, the app checks the layers in order — LRU → DataStore + JSON → Firestore — ensuring the fastest available data source is always used first. | Juan |

---

# Multi-Threading Strategies

| Strategy | Description |
|---|---|
| Coroutines with Dispatchers | Background operations are executed using coroutines with dispatchers to prevent UI blocking during heavy processing. |
| Multiple Concurrent Coroutines | Multiple coroutines run simultaneously for occupancy calculations, notifications, synchronization, and analytics processing. |
| Input/Output Dispatchers | IO dispatchers manage Firebase communication, local persistence, and cache synchronization asynchronously. |
| Task Result Coordination | Concurrent task results are aggregated safely before updating the UI or local cache state. |
| Background Processing Isolation | Heavy computations are isolated from the main thread to maintain smooth UI rendering and responsiveness. |
| Parallel Coroutines with Mixed Dispatchers (Nearby Parking) | Inside `fetchFromFirestoreWithParallelCoroutines()`, two `async` blocks run concurrently within a `coroutineScope`: `parkingJob` on `Dispatchers.IO` fetches documents from Firestore, while `distanceJob` on `Dispatchers.Default` performs CPU-bound Haversine distance calculations via `android.location.Location.distanceBetween`. Both results are combined with `await()` before sorting and returning. SharedPreferences writes are also dispatched on `Dispatchers.IO` to avoid blocking the main thread. |

| Name | Feature | Description | Owner |
|---|---|---|---|
| Multithreading Strategy | ParkingStats | Implemented a 3-coroutine nested architecture using Kotlin Coroutines within the MVVM pattern. The Main coroutine acts as the orchestrator launched via viewModelScope.launch, coordinating all data flow and UI updates. An IO coroutine (async(Dispatchers.IO)) handles the Firestore network call to fetch vehicleRecords, keeping network operations off the Main thread. A Default coroutine (async(Dispatchers.Default)) handles all CPU-intensive computations including grouping records by day, counting sessions per floor, calculating averages, and building the avgDurationByDay map. A second IO coroutine persists results to DataStore and the JSON backup file after computation. This separation ensures the Main thread is never blocked, preventing ANR errors and keeping the UI responsive throughout the data loading lifecycle. | Juan |

---
# Features implemented for Sprint 4


## 1. Notifications Feature — Mateo Rincon
# Disclaimer: Feature-conditions-points-lines implemented
### This feature contains: New View, Threading Strategies, Connectivity Scenarios, Cache use and Local storage usage ALL OF THIS WAS IMPLEMENTED IN ONLY 2 FILES (not much lines of code but very usefull and complete)

### Overview

The Notifications feature provides a proactive and reactive local alert system designed to optimize driver flow toward the SD Building parking facility. The system leverages iOS local push notifications through the `UserNotifications` framework to keep users informed about parking availability and connectivity changes in real time.

The feature focuses on two critical operational scenarios:

- **Critical Capacity Alert (Threshold Notification)**
  Instantly notifies the user when the number of available parking spots drops below a custom threshold configured by the user.

- **Connection Loss Alert (Basement Mode)**
  Detects when the user enters areas without network coverage (e.g., underground parking levels) and displays the last valid known parking availability status using locally cached data.

---

## Architecture Overview

```text
[Network Stream / UI Events]
       │
       ▼
 ┌──────────────┐     Heavy Calculations     ┌──────────────────┐
 │  Main Queue  │ ────────────────────────>  │ Background Queue │
 │ (UI Updates) │ <────────────────────────  │ (QoS: UserInit)  │
 └──────────────┘    Dispatch Notifications  └──────────────────┘
```

---

## Core Functionalities

### 1. Critical Capacity Threshold Notifications

#### Description

Users can configure a personalized parking availability threshold through the application interface.

When the number of free parking spots becomes lower than the configured value, the system immediately triggers a local notification.

#### User Configuration

- Adjustable range: `1 - 60` available spots
- UI Component: `Stepper`
- Persistence mechanism: `UserDefaults`

#### Notification Trigger Logic

```swift
if availableSpots < userThreshold {
    sendLocalNotification()
}
```

#### Purpose

This functionality allows drivers to make informed decisions before arriving at the building, reducing unnecessary traffic and congestion.

---

### 2. Basement Mode (Offline Connectivity Detection)

#### Description

The system detects network connectivity loss using Apple's `Network` framework (`NWPathMonitor`).

When the device loses connectivity:

1. The app immediately switches to offline mode.
2. The latest cached parking state is retrieved locally.
3. A local notification informs the user about the last known parking availability.

#### Example Scenario

```text
User enters underground parking →
Network signal is lost →
App retrieves cached parking snapshot →
Notification is dispatched instantly
```

#### Benefits

- Provides continuity during connectivity interruptions
- Maintains usability inside underground parking levels
- Avoids dependency on real-time backend access

---

## Local Persistence Strategy

### UserDefaults Storage

The feature uses `UserDefaults` for lightweight and low-latency local persistence.

#### Stored Key

```text
parking_spot_threshold
```

#### Storage Behavior

- The threshold value is saved synchronously every time the user updates the `Stepper`.
- During manager initialization:
  - The value is automatically restored from local storage.
  - If no value exists, the system defaults to:

```text
Default Threshold = 5 free spots
```

#### Design Rationale

Using local storage avoids:

- Unnecessary cloud database reads
- Additional Firebase costs
- Network latency for preference retrieval

---

## Offline Cache Strategy

### SpotArrayMap Data Structure

To support offline operation, the application maintains a local in-memory cache of parking spot states.

#### Core Component

```text
SpotArrayMap
```

#### Design Characteristics

The structure is implemented using low-level array-based principles optimized for fast access and updates.

#### Time Complexity

| Operation | Complexity |
|-----------|------------|
| Insert | O(logN) |
| Update | O(logN) |
| Search | O(logN) |

The implementation relies on:

- Ordered arrays
- Binary search algorithms
- Unique spot identifiers

#### Operational Flow

While the application remains online:

1. Live parking updates are continuously received from `ParkingViewModel`
2. The cache is updated in real time
3. The latest parking state snapshot is preserved locally

When connectivity is lost:

1. The cached snapshot becomes the primary data source
2. Availability calculations are performed locally
3. Notifications are dispatched without backend dependency

---

## Concurrency & Threading Model

### Grand Central Dispatch (GCD) Implementation

The system uses a structured concurrency model based on `Grand Central Dispatch` to prevent UI degradation caused by heavy parking data processing.

---

### Main Queue Responsibilities

```swift
DispatchQueue.main
```

#### Responsibilities

- SwiftUI rendering
- User interaction handling
- Updating `@Published` reactive properties
- Notification banner presentation

#### Goal

Maintain smooth UI performance at approximately:

```text
60 FPS
```

---

### Background Queue Responsibilities

```swift
DispatchQueue(label:qos:)
```

#### QoS Level

```text
.userInitiated
```

#### Responsibilities

- SpotArrayMap updates
- Free spot counting
- Threshold evaluation
- Passive network monitoring
- Cache synchronization

#### Design Benefits

- Prevents dropped frames
- Avoids UI blocking
- Isolates computationally expensive operations

---

### Native Delegate Coordination

The system adopts:

- `NSObject`
- `UNUserNotificationCenterDelegate`

to safely coordinate communication between background processing and UI presentation threads.

This guarantees that all visual notification rendering occurs safely on the main thread.

---

## Network Connectivity Scenarios

The system predicts and reacts to connectivity changes using:

```swift
NWPathMonitor
```

---

### Scenario 1 — Online Mode

| Property | Value |
|----------|-------|
| Network Status | `path.status == .satisfied` |
| Data Source | Remote Server / ParkingViewModel |
| Cache State | Continuously Updated |

#### Behavior

- Live parking data is streamed continuously
- SpotArrayMap cache remains synchronized
- User threshold is evaluated dynamically

---

### Scenario 2 — Connection Loss (Basement Mode)

| Property | Value |
|----------|-------|
| Network Status | `path.status == .unsatisfied` |
| Data Source | Local Cache (SpotArrayMap) |
| Connectivity | Offline |

#### Behavior

- Connectivity loss is detected instantly
- The cached parking snapshot becomes active
- Local notification is dispatched immediately

#### Objective

Provide uninterrupted parking awareness in underground levels or low-signal environments.

---

### Scenario 3 — Sandbox Simulation Mode

| Property | Value |
|----------|-------|
| Physical Network | Unmodified |
| Data Source | Injected Test Parameters |
| Purpose | UX Validation |

#### Behavior

The system bypasses real parking data and sends controlled test notifications directly to the iOS notification subsystem.

#### Purpose

Allows developers and testers to validate:

- Notification appearance
- Sound behavior
- Timing
- UX interactions

without affecting production parking state data.

---

## Frameworks & Technologies

| Technology | Purpose |
|------------|---------|
| `UserNotifications` | Local notification delivery |
| `UserDefaults` | Persistent local settings |
| `NWPathMonitor` | Network connectivity monitoring |
| `Grand Central Dispatch (GCD)` | Concurrency management |
| `SwiftUI` | Reactive UI rendering |
| `@Published` | State synchronization |
| `SpotArrayMap` | Offline parking cache |

---

## Performance Considerations

### Optimizations Implemented

- Background-thread heavy processing
- Binary-search cache operations
- Synchronous lightweight preference persistence
- Offline-first availability recovery
- Minimal UI-thread workload

### Expected Results

- Stable UI rendering
- Fast notification dispatch
- Reduced backend dependency
- Improved underground usability
- Efficient memory operations

---

## Future Improvements

Potential future enhancements include:

- Remote push notification support
- Historical occupancy analytics
- Predictive parking forecasting
- Cloud-synchronized user preferences
- Adaptive notification frequency
- Multi-building support

## Authors

| Name | Responsibility |
|------|---------------|
| Mateo Rincon | Feature implementation, notifications system, offline detection |

---
---

# 2. My Parking History — Juan Esteban Jiménez (Juanes)

## Overview

The My Parking History feature provides drivers with a complete, filterable view of their completed parking sessions. It pairs each entry record with its matching exit record to build a `ParkingSession` object that carries the duration, cost in COP, floor, date, and whether the daily pricing cap was hit.

- **What it does:** Shows all completed parking sessions grouped by calendar month, with a summary card and a segmented filter for time period selection.
- **Why it exists:** The raw vehicle records in Firestore are entry/exit pairs — this feature pairs them and presents the result as human-readable sessions with cost information.
- **Problem solved:** Drivers had no way to review how much they spent or how long they parked in past sessions.
- **Main user interactions:** Open the view, switch between All / Week / Month / Year filters, read per-session cost and duration, refresh data.
- **Core technologies:** Swift `actor`, `NSCache`, `KeyValueStore`, `NetworkMonitor`, SwiftUI.

---

## Architecture Overview

```text
[User opens My History]
         │
         ▼
 ┌───────────────────┐
 │   MyHistoryView   │  (SwiftUI — @MainActor)
 └───────────────────┘
         │  calls load(records:userPlates:)
         ▼
 ┌────────────────────────────┐
 │  ParkingHistoryViewModel   │  (@MainActor ObservableObject)
 │  ┌─────────────────────┐   │
 │  │  NSCache (L1)       │   │  in-memory, evicted under pressure
 │  └─────────────────────┘   │
 │  ┌─────────────────────┐   │
 │  │  KeyValueStore (L2) │   │  JSON on disk, survives restarts
 │  └─────────────────────┘   │
 └────────────────────────────┘
         │  await actor.buildSessions(...)
         ▼
 ┌───────────────────┐
 │  HistoryProcessor │  (Swift actor — off MainActor)
 │  pairs entry/exit │
 │  computes cost    │
 └───────────────────┘
         │
         ▼
 ┌───────────────────┐
 │  ParkingConfig    │  calculateFee(hours:currentDayTotal:)
 └───────────────────┘
```

---

## Core Functionalities

### 1. Session Pairing & Cost Computation

#### Description

A Swift `actor` named `HistoryProcessor` filters exit records that belong to the user's plates, maps each to a `ParkingSession` value, and sorts them newest-first. Running inside an actor guarantees serial access to its state and schedules the work off the MainActor automatically — preventing UI jank on large record sets.

#### User Interaction

- Triggered automatically on view appear (`.task {}`)
- User sees a `ProgressView` loading card while processing runs
- On completion, sessions appear grouped by month

#### Business Logic

- Filters `VehicleRecord` where `type == .exit` and `plate` is in the user's plate set
- Discards records with no `durationHours` or `durationHours <= 0`
- Calls `ParkingConfig.calculateFee(hours:currentDayTotal:)` to derive `costCOP`
- Reads `hitDailyCap` directly from the record

#### Example

```swift
private actor HistoryProcessor {
    func buildSessions(
        from records: [VehicleRecord],
        userPlates: Set<String>
    ) -> [ParkingSession] {
        records
            .filter { $0.type == .exit && userPlates.contains($0.plate.uppercased()) }
            .compactMap { r -> ParkingSession? in
                guard let dur = r.durationHours, dur > 0 else { return nil }
                let cost = ParkingConfig.calculateFee(hours: dur, currentDayTotal: 0)
                return ParkingSession(
                    id:            "\(r.plate)-\(r.timestamp.timeIntervalSince1970)",
                    plate:         r.plate,
                    floor:         r.floor ?? 0,
                    date:          r.timestamp,
                    durationHours: dur,
                    costCOP:       cost,
                    hitCap:        r.hitDailyCap
                )
            }
            .sorted { $0.date > $1.date }
    }
}
```

#### Purpose

Offloads the filtering and mapping work from the MainActor, keeping the UI thread free for animations and interactions while potentially thousands of records are processed.

---

### 2. Time-Period Filter & Grouped Display

#### Description

A segmented `Picker` lets the user narrow sessions to the current week, month, or year. The filtered list is then grouped by calendar month with section headers. A summary card at the top aggregates session count, total time, and total cost for the visible period.

#### Workflow

```text
User taps filter segment →
$historyVM.filter updates →
filteredSessions recomputes via Calendar.isDate(_:equalTo:toGranularity:) →
sessionsByMonth regroups and re-sorts →
SwiftUI re-renders list with new sections
```

#### Benefits

- Users can isolate spending for a specific period at a glance
- `Calendar.isDate(_:equalTo:toGranularity:)` respects locale-aware week/month boundaries
- Section headers give visual rhythm to a long list

---

## Local Persistence Strategy

### Storage Mechanism

Two-layer cache: `NSCache` (in-memory) + `KeyValueStore` (JSON on disk).

```text
hist_<sorted_plate_list>
```

### Persistence Behavior

- **Save:** After each successful `load`, the result is stored in both NSCache and written to disk via `KeyValueStore.put(_:forKey:)`.
- **Restore online:** Memory cache is checked first; if missing, the actor recomputes from live records.
- **Restore offline:** `loadCachedIfOffline` checks NSCache → KeyValueStore in order.
- **Default:** Empty session list until first successful load.

### Design Rationale

NSCache handles same-session re-opens with zero latency and self-evicts under memory pressure. KeyValueStore handles cross-launch persistence so the driver sees history immediately on restart even before Firestore responds.

---

## Data Structures & Cache Strategy

### Core Data Structure

```text
ParkingHistoryCache  (Codable struct)
  └── [ParkingSession]   — array sorted newest-first
  └── savedAt: Date      — timestamp for "cached X ago" footer
```

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| NSCache read | O(1) |
| KeyValueStore read | O(1) disk I/O |
| Session build (actor) | O(n) over all records |
| Filter | O(n) |
| Group by month | O(n log n) |

---

## Concurrency & Threading Model

### Concurrency Strategy

Swift `actor` — provides data-race safety without manual locking and runs work automatically off the MainActor.

---

### Main Thread Responsibilities

```swift
@MainActor final class ParkingHistoryViewModel: ObservableObject
```

#### Responsibilities

- Publishing `allSessions`, `filter`, `isLoading`, `isOfflineCopy` to the UI
- Calling `await processor.buildSessions(...)` and awaiting the result
- Writing to NSCache and KeyValueStore after the actor returns

---

### Background Processing

```swift
private actor HistoryProcessor
```

#### QoS Level

```text
Swift cooperative thread pool (actor executor)
```

#### Responsibilities

- Filtering records by plate and type
- Mapping records to `ParkingSession` value types
- Computing cost via `ParkingConfig.calculateFee`
- Sorting sessions newest-first

#### Design Benefits

- Prevents UI blocking during large record set processing
- Actor serialisation removes the need for manual locks
- Zero thread management code required

---

## Network & Connectivity Scenarios

### Scenario 1 — Online

| Property | Value |
|----------|-------|
| State | Connected |
| Data Source | `ParkingViewModel.vehicleRecords` (live Firestore listener) |
| Connectivity | `NetworkMonitor.isConnected == true` |

#### Behavior

`load(records:userPlates:)` is called. If an NSCache hit exists, it returns immediately. Otherwise the actor processes live records, results are cached and displayed.

---

### Scenario 2 — Offline

| Property | Value |
|----------|-------|
| State | No connection |
| Data Source | NSCache → KeyValueStore |
| Connectivity | `NetworkMonitor.isConnected == false` |

#### Behavior

`loadCachedIfOffline` is called. An orange banner — "Showing cached history — live updates paused" — appears with a relative timestamp. If no cache exists, the empty state is shown.

---

## Frameworks & Technologies

| Technology | Purpose |
|------------|---------|
| `SwiftUI` | Reactive UI rendering |
| `Swift actor` | Off-MainActor session processing |
| `NSCache` | In-memory session cache |
| `KeyValueStore` | JSON disk persistence |
| `NetworkMonitor` | Connectivity detection |
| `ParkingConfig` | Fee calculation |
| `Calendar` | Locale-aware date filtering |

---

## Performance Considerations

### Optimizations Implemented

- Actor isolates CPU work off the MainActor — no frame drops during record processing
- NSCache hit-path skips all computation on re-open within the same session
- `Calendar.isDate(_:equalTo:toGranularity:)` avoids manual date arithmetic

### Expected Results

- View opens with cached data in < 1 ms on re-open
- Offline mode degrades gracefully with no empty screens

---

## Testing Strategy

### Manual Testing

- Open with an account that has parking records → sessions appear grouped by month
- Switch filter segments → list updates correctly
- Turn on Airplane Mode → orange banner appears, cached sessions visible
- Tap refresh while offline → button is disabled

### Simulation / Sandbox Testing

- Seed Firestore with test entry/exit pairs, verify session pairing and cost calculation
- Test with no records → empty state shown

---

## Known Limitations

- `currentDayTotal` is passed as 0 to `calculateFee` for history — cumulative daily totals are not reconstructed retroactively
- Sessions are rebuilt from the in-memory `vehicleRecords` snapshot; very old records not in the listener window may not appear

---

## Future Improvements

- Paginated loading for accounts with large record histories
- Export sessions as CSV
- Daily cap reconstruction for accurate historical cost

---

## Authors

| Name | Responsibility |
|------|---------------|
| Juan Esteban Jiménez (Juanes) | Feature implementation, ViewModel, caching, offline support |

### Last Updated

```text
2026-05-21
```

---
---

# 3. My Parking Stats — Juan Esteban Jiménez (Juanes)

## Overview

The My Parking Stats feature provides drivers with a personal analytics dashboard derived from their Firestore parking history. It aggregates completed sessions to surface high-level KPIs, identify behavioral patterns (busiest day, favourite floor), and render a weekday duration chart.

- **What it does:** Shows total sessions, total hours, total cost, average session duration, busiest parking day, favourite floor, and a bar chart of average duration by day of week.
- **Why it exists:** Drivers have no visibility into their own parking habits — this view makes patterns explicit.
- **Problem solved:** No personal analytics existed in the app before Sprint 4.
- **Main user interactions:** Open view, read KPIs and charts, pull to refresh, navigate away and back instantly from cache.
- **Core technologies:** `async let` (5 parallel tasks), `NSCache`, `KeyValueStore`, `NetworkMonitor`, SwiftUI.

---

## Architecture Overview

```text
[Profile → Analytics → My Parking Stats]
              │
              ▼
 ┌────────────────────────┐
 │    PersonalStatsView   │  (SwiftUI)
 └────────────────────────┘
              │  load(records:userPlates:)
              ▼
 ┌────────────────────────────┐
 │  PersonalStatsViewModel    │  (@MainActor ObservableObject)
 │  ┌──────────────────────┐  │
 │  │  NSCache (L1)        │  │
 │  └──────────────────────┘  │
 │  ┌──────────────────────┐  │
 │  │  KeyValueStore (L2)  │  │
 │  └──────────────────────┘  │
 └────────────────────────────┘
              │  async let ×5 (cooperative thread pool)
              ▼
 ┌──────────────────────────────────────────┐
 │  countItems  sumDoubles  findBusiestDay  │
 │  findMostFrequentFloor  avgByWeekday     │  (nonisolated static — parallel)
 └──────────────────────────────────────────┘
```

---

## Core Functionalities

### 1. Parallel Stats Computation via `async let`

#### Description

Five independent statistics are computed simultaneously using `async let`. Each helper is declared `private nonisolated static` so Swift schedules it on the cooperative thread pool rather than the MainActor, achieving true parallelism.

#### User Interaction

- User taps "My Parking Stats" in Profile → Analytics
- `ProgressView` loading card appears while tasks run
- All five results materialise at once when the last `await` returns
- KPI cards, insight cards, and the weekday chart render together

#### Business Logic

1. Exit records belonging to the user's plates are extracted on the MainActor as Sendable-safe value slices.
2. Five child tasks are spawned simultaneously with `async let`.
3. A single `await (task1, task2, task3, task4, task5)` collects all results.
4. Total cost is computed on the MainActor using `ParkingConfig.calculateFee`.
5. A `PersonalStatsSnapshot` is assembled and written to both cache layers.

#### Example

```swift
async let sessionsTask   = Self.countItems(timestamps.count)
async let hoursTask      = Self.sumDoubles(durations)
async let busiestDayTask = Self.findBusiestWeekday(timestamps)
async let floorTask      = Self.findMostFrequentFloor(floors)
async let weekdaysTask   = Self.avgDurationsByWeekday(tsAndDur)

let (sessions, hours, busDay, topFloor, weekdays) = await (
    sessionsTask, hoursTask, busiestDayTask, floorTask, weekdaysTask
)
```

#### Purpose

Computing all five metrics sequentially on the MainActor would block UI interactions. `async let` parallelises the work across Swift's cooperative thread pool, reducing total computation time to the duration of the slowest single task.

---

### 2. KPI Cards + Insight Cards + Weekday Chart

#### Description

Three layers of information: a row of three KPI stat cards (sessions, total time, total paid), two insight cards (busiest day of week, favourite floor), and a horizontal bar chart showing average parking duration per day.

#### Workflow

```text
PersonalStatsSnapshot published →
summaryRow(snap) renders 3 KPI cards →
avgDurationCard(snap) renders large average number →
insightRow(snap) renders 2 insight cards →
weekdayChart(snap) renders GeometryReader proportional bars
```

#### Benefits

- KPI cards give an immediate quantitative summary
- Insight cards surface behavioural patterns without requiring the user to interpret raw numbers
- Weekday chart reveals whether the user parks more on weekdays vs. weekends

---

## Local Persistence Strategy

### Storage Mechanism

`NSCache<NSString, PersonalStatsBox>` (in-memory) + `KeyValueStore<String, PersonalStatsSnapshot>` (JSON on disk, scope: `"juanes.personal_stats"`).

```text
stats_<sorted_plate_list>
```

### Persistence Behavior

- **Save:** Written to both layers after every successful `load`.
- **Restore online:** NSCache checked first; if miss, recomputes from live records.
- **Restore offline:** `loadCachedIfOffline` checks NSCache → KeyValueStore.
- **Default:** `snapshot == nil` → empty state shown until first load.

### Design Rationale

`PersonalStatsSnapshot` is a `Codable` struct — trivially serialisable to JSON without schema migration risk. The two-layer approach means navigating away and back in the same session costs zero CPU (NSCache hit), while cross-launch access costs only a disk read.

---

## Data Structures & Cache Strategy

### Core Data Structure

```text
PersonalStatsSnapshot  (Codable struct)
  totalSessions: Int
  totalHours: Double
  totalCostCOP: Double
  avgDurationHours: Double
  busiestDayName: String?
  busiestDayCount: Int
  mostUsedFloor: Int?
  mostUsedFloorCount: Int
  weekdayAvgDurations: [String: Double]   — key: "Mon"…"Sun"
  savedAt: Date
```

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| NSCache read | O(1) |
| KeyValueStore read | O(1) disk I/O |
| `findBusiestWeekday` | O(n) |
| `findMostFrequentFloor` | O(n) |
| `avgDurationsByWeekday` | O(n) |
| Total (parallel) | O(n) wall-clock |

---

## Concurrency & Threading Model

### Concurrency Strategy

`async let` with `nonisolated static` helpers — spawns child tasks on Swift's cooperative thread pool with zero boilerplate.

---

### Main Thread Responsibilities

```swift
@MainActor final class PersonalStatsViewModel: ObservableObject
```

#### Responsibilities

- Extracting Sendable-safe slices from `[VehicleRecord]` before spawning tasks
- Collecting `async let` results via the single `await (...)` tuple
- Publishing `snapshot` to drive SwiftUI re-renders

---

### Background Processing

```swift
private nonisolated static func findBusiestWeekday(_ timestamps: [Date]) async -> ...
private nonisolated static func findMostFrequentFloor(_ floors: [Int]) async -> ...
private nonisolated static func avgDurationsByWeekday(_ data: [(Date, Double)]) async -> ...
```

#### QoS Level

```text
Swift cooperative thread pool
```

#### Responsibilities

- Weekday frequency counting
- Floor frequency counting
- Duration averaging per weekday bucket

#### Design Benefits

- All five tasks start simultaneously — no sequential bottleneck
- `nonisolated` enforcement prevents accidental MainActor captures
- Results collected in a single structured `await` — no callback nesting

---

## Network & Connectivity Scenarios

### Scenario 1 — Online

| Property | Value |
|----------|-------|
| State | Connected |
| Data Source | Live `ParkingViewModel.vehicleRecords` |
| Connectivity | `NetworkMonitor.isConnected == true` |

#### Behavior

`load` is called. NSCache checked first. On miss, five tasks run in parallel, snapshot is assembled, cached, and published to the view.

---

### Scenario 2 — Offline

| Property | Value |
|----------|-------|
| State | No connection |
| Data Source | NSCache → KeyValueStore |
| Connectivity | `NetworkMonitor.isConnected == false` |

#### Behavior

`loadCachedIfOffline` is called. Orange banner "Offline — Showing cached stats" appears with last-updated timestamp. Data is still fully browsable.

---

## Frameworks & Technologies

| Technology | Purpose |
|------------|---------|
| `SwiftUI` | Reactive UI, `GeometryReader` bar chart |
| `async let` | Parallel metric computation |
| `NSCache` | In-memory snapshot cache |
| `KeyValueStore` | JSON disk persistence |
| `NetworkMonitor` | Connectivity detection |
| `ParkingConfig` | Fee calculation |
| `Calendar` | Weekday component extraction |

---

## Performance Considerations

### Optimizations Implemented

- Five metrics computed in parallel — wall-clock time equals the slowest task, not the sum
- NSCache hit returns snapshot in < 1 ms on re-open
- `nonisolated static` helpers guarantee cooperative thread pool scheduling

### Expected Results

- Zero MainActor blocking during computation
- Instant re-open within same app session

---

## Testing Strategy

### Manual Testing

- Open with an account with parking records → all KPI cards populate
- Navigate away and back → data reappears instantly (NSCache)
- Airplane Mode → orange offline banner, cached data shown
- New account with no records → empty state shown

### Simulation / Sandbox Testing

- Seed records across multiple weekdays → verify busiest day card
- Seed records on multiple floors → verify favourite floor card

---

## Known Limitations

- `currentDayTotal` is not reconstructed for historic cost, so cost total is an approximation
- Weekday chart shows average duration — a single long session on one day skews that day's average

---

## Future Improvements

- Time-of-day heatmap chart
- Month-over-month trend comparison
- Cost projection based on usage patterns

---

## Authors

| Name | Responsibility |
|------|---------------|
| Juan Esteban Jiménez (Juanes) | Feature implementation, ViewModel, parallel computation, caching |

### Last Updated

```text
2026-05-21
```

---
---

# 4. Cost Breakdown — Juan Esteban Jiménez (Juanes)

## Overview

The Cost Breakdown feature gives drivers a financial analytics view of their parking spend. It computes monthly spending totals, average cost per session, daily cap hit rate, and average cost per floor — all derived from Firestore vehicle records.

- **What it does:** Renders a KPI row (all-time spent, avg/session, cap-hit %), a monthly spending bar chart, and a cost-by-floor bar chart.
- **Why it exists:** Drivers had no way to understand how much they spend on parking over time or which floors cost them the most.
- **Problem solved:** Financial transparency for regular parking users.
- **Main user interactions:** Open view, read KPI cards and charts, refresh, navigate away and back.
- **Core technologies:** `async let` (4 parallel tasks), `NSCache`, `KeyValueStore`, `NetworkMonitor`, SwiftUI `GeometryReader`.

---

## Architecture Overview

```text
[Profile → Analytics → Cost Breakdown]
               │
               ▼
 ┌─────────────────────────┐
 │    CostBreakdownView    │  (SwiftUI)
 └─────────────────────────┘
               │  load(records:userPlates:)
               ▼
 ┌──────────────────────────────┐
 │  CostBreakdownViewModel      │  (@MainActor ObservableObject)
 │  ┌────────────────────────┐  │
 │  │  NSCache (L1)          │  │
 │  └────────────────────────┘  │
 │  ┌────────────────────────┐  │
 │  │  KeyValueStore (L2)    │  │
 │  └────────────────────────┘  │
 └──────────────────────────────┘
               │  async let ×4
               ▼
 ┌──────────────────────────────────────┐
 │  computeMonthly  computeAvgPerSession│
 │  computeCapHitRate  computeFloorCosts│  (nonisolated static — parallel)
 └──────────────────────────────────────┘
               │
               ▼
 ┌──────────────────┐
 │  ParkingConfig   │  calculateFee(hours:currentDayTotal:)
 └──────────────────┘
```

---

## Core Functionalities

### 1. Four Parallel Financial Metrics via `async let`

#### Description

Four independent financial metrics are computed simultaneously. Each helper is `private nonisolated static`, guaranteeing execution on Swift's cooperative thread pool rather than the MainActor.

#### User Interaction

- Triggered by `.task {}` on view appear
- `ProgressView` loading card displayed while tasks run
- KPI row, monthly chart, and floor chart render simultaneously when all four tasks complete

#### Business Logic

- Exit records belonging to user plates are extracted into Sendable-safe value slices on the MainActor.
- `computeMonthly` groups exits by `"MMM yyyy"` label and sums cost per bucket.
- `computeAvgPerSession` divides total cost by session count.
- `computeCapHitRate` counts `hitDailyCap == true` records as a percentage.
- `computeFloorCosts` computes average cost per floor using per-floor sums and counts.

#### Example

```swift
async let monthlyTask = Self.computeMonthly(exitsCopy)
async let avgTask     = Self.computeAvgPerSession(durations)
async let capTask     = Self.computeCapHitRate(capFlags)
async let floorTask   = Self.computeFloorCosts(floorTuples)

let (monthly, avg, capRate, floorCosts) = await (
    monthlyTask, avgTask, capTask, floorTask
)
```

#### Purpose

Serial computation on the MainActor would block UI rendering. Running all four in parallel reduces total computation time to the duration of the single slowest task.

---

### 2. Proportional Bar Charts (Monthly & Floor)

#### Description

Two horizontal bar charts rendered using `GeometryReader` for proportional width calculation. Monthly chart uses green bars; floor chart uses indigo bars. Bar width = `containerWidth × (value / maxValue)`.

#### Workflow

```text
CostBreakdownSnapshot published →
monthlyChart(snap): max = highest monthly total →
each bar width = geo.size.width × (point.totalCOP / max) →
floorCostCard(snap): sorted descending by avg cost →
each bar width = geo.size.width × (avg / maxAvg)
```

#### Benefits

- No external chart library — pure SwiftUI
- Proportional bars make relative comparisons immediate
- Floor chart sorted descending — most expensive floor always at top

---

## Local Persistence Strategy

### Storage Mechanism

`NSCache<NSString, CostBox>` (in-memory) + `KeyValueStore<String, CostBreakdownSnapshot>` (JSON on disk, scope: `"juanes.cost_breakdown"`).

```text
cost_<sorted_plate_list>
```

### Persistence Behavior

- **Save:** Written to both layers after every successful `load`.
- **Restore online:** NSCache checked first; on miss, four tasks recompute.
- **Restore offline:** `loadCachedIfOffline` checks NSCache → KeyValueStore.
- **Default:** `snapshot == nil` → empty state shown.

### Design Rationale

`CostBreakdownSnapshot` is a flat `Codable` struct — fast to serialise and deserialise with no migration risk. Scope isolation (`"juanes.cost_breakdown"`) prevents collision with other features' disk stores.

---

## Data Structures & Cache Strategy

### Core Data Structure

```text
CostBreakdownSnapshot  (Codable struct)
  monthlyPoints:  [MonthlyCostPoint]   — sorted chronologically
  avgPerSession:  Double
  capHitPct:      Double               — 0–100
  costPerFloor:   [String: Double]     — key: "Floor 1"
  totalAllTime:   Double
  savedAt:        Date
```

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| NSCache read | O(1) |
| KeyValueStore read | O(1) disk I/O |
| `computeMonthly` | O(n) |
| `computeFloorCosts` | O(n) |
| Total (parallel) | O(n) wall-clock |

---

## Concurrency & Threading Model

### Concurrency Strategy

`async let` with `nonisolated static` helpers.

---

### Main Thread Responsibilities

```swift
@MainActor final class CostBreakdownViewModel: ObservableObject
```

#### Responsibilities

- Slicing exit records into Sendable-safe collections before spawning tasks
- Awaiting the four `async let` results as a tuple
- Writing snapshot to cache layers and publishing to the view

---

### Background Processing

```swift
private nonisolated static func computeMonthly(_ exits: [VehicleRecord]) async -> [MonthlyCostPoint]
private nonisolated static func computeAvgPerSession(_ durations: [Double]) async -> Double
private nonisolated static func computeCapHitRate(_ flags: [Bool]) async -> Double
private nonisolated static func computeFloorCosts(_ data: [(Double, Int)]) async -> [String: Double]
```

#### QoS Level

```text
Swift cooperative thread pool
```

#### Design Benefits

- Four independent metrics never block each other
- `nonisolated` enforcement prevents accidental MainActor captures
- Results collected in a single structured `await`

---

## Network & Connectivity Scenarios

### Scenario 1 — Online

| Property | Value |
|----------|-------|
| State | Connected |
| Data Source | Live `ParkingViewModel.vehicleRecords` |
| Connectivity | `NetworkMonitor.isConnected == true` |

#### Behavior

`load` called. NSCache checked first. On miss, four tasks run in parallel, snapshot assembled and cached.

---

### Scenario 2 — Offline

| Property | Value |
|----------|-------|
| State | No connection |
| Data Source | NSCache → KeyValueStore |
| Connectivity | `NetworkMonitor.isConnected == false` |

#### Behavior

`loadCachedIfOffline` called. Orange banner "Offline — Showing cached breakdown" appears. All charts render from the cached snapshot.

---

## Frameworks & Technologies

| Technology | Purpose |
|------------|---------|
| `SwiftUI` | UI rendering, `GeometryReader` bar charts |
| `async let` | Parallel financial metric computation |
| `NSCache` | In-memory snapshot cache |
| `KeyValueStore` | JSON disk persistence |
| `NetworkMonitor` | Connectivity detection |
| `ParkingConfig` | Fee calculation |

---

## Performance Considerations

### Optimizations Implemented

- Four metrics computed in parallel — wall-clock time = slowest task, not sum
- NSCache hit on re-open costs zero CPU
- Bar charts use `GeometryReader` instead of a heavy third-party library

### Expected Results

- Instant re-open within same session
- Offline degradation with no empty screens

---

## Testing Strategy

### Manual Testing

- Open with parking records → KPI row, monthly chart, floor chart all populate
- Navigate away and back → instant re-open from NSCache
- Airplane Mode → cached data visible, orange banner shown
- Cap-hit KPI turns orange when > 20%

### Simulation / Sandbox Testing

- Seed records with `hitDailyCap = true` → verify cap-hit percentage
- Seed records across multiple floors → verify floor chart ordering

---

## Known Limitations

- `currentDayTotal` passed as 0 to `calculateFee` — daily cap context not reconstructed retroactively
- `costPerFloor` is average cost, not total

---

## Future Improvements

- Weekly spending chart
- Projected monthly cost based on usage rate
- Export spending report as PDF

---

## Authors

| Name | Responsibility |
|------|---------------|
| Juan Esteban Jiménez (Juanes) | Feature implementation, ViewModel, parallel computation, caching, charts |

### Last Updated

```text
2026-05-21
```

---
---

# 5. Floor Monitor — Juan Esteban Jiménez (Juanes)

## Overview

The Floor Monitor provides drivers with a real-time occupancy dashboard for all parking floors. It shows available spots, total capacity, average stay duration, and an availability trend indicator per floor. Drivers can star favourite floors to pin them to the top of the list.

- **What it does:** Displays a card per floor with live occupancy, a proportional progress bar, trend arrow (up/down/same), avg stay, and a star toggle. Auto-refreshes every 30 seconds.
- **Why it exists:** Drivers navigating to the building want to know which floor has the most available spots before they arrive.
- **Problem solved:** The existing SpotsView shows individual spots per floor but not a cross-floor summary at a glance.
- **Main user interactions:** Open from SpotsView toolbar → read floor cards → star/unstar floors → tap refresh.
- **Core technologies:** `withTaskGroup`, `KeyValueStore`, `NetworkMonitor`, SwiftUI, `Task.sleep` repeat loop.

---

## Architecture Overview

```text
[SpotsView toolbar — antenna button]
              │
              ▼
 ┌──────────────────────┐
 │   FloorMonitorView   │  (SwiftUI sheet)
 └──────────────────────┘
              │  refresh(spots:records:)
              ▼
 ┌────────────────────────────┐
 │  FloorMonitorViewModel     │  (@MainActor ObservableObject)
 │  ┌──────────────────────┐  │
 │  │  watchedFloors: Set  │  │  in-memory + KeyValueStore
 │  └──────────────────────┘  │
 └────────────────────────────┘
              │  withTaskGroup — one child task per floor
              ▼
 ┌──────────────────────────────────────┐
 │  Child Task (Floor 1) | (Floor 2) …  │  parallel on cooperative pool
 │  available count, avg stay, trend    │
 └──────────────────────────────────────┘
              │
              ▼
 ┌──────────────────────┐
 │  [Int: FloorSnapshot]│  published to view
 └──────────────────────┘
```

---

## Core Functionalities

### 1. Concurrent Floor Refresh via `withTaskGroup`

#### Description

Each floor's occupancy statistics are computed in a separate child task inside a `withTaskGroup`, so all floors are processed in parallel. The number of child tasks equals the number of distinct floors in the current `ParkingSpot` array.

#### User Interaction

- Triggered on view appear (`.task {}`) and again every 30 seconds via a `repeat` loop
- Also triggered when `vm.spots.count` changes via `.onChange` — live Firestore updates propagate immediately
- Manual refresh via top-right toolbar button
- `ProgressView` header shown while `isRefreshing == true`

#### Business Logic

For each floor, a child task computes:
- `available` — count of spots where `isAvailable == true`
- `total` — total spots on that floor
- `avgStayHours` — mean `durationHours` of exit records on that floor
- `trend` — `.up` / `.down` / `.same` compared to the previous snapshot's `available` count

#### Example

```swift
await withTaskGroup(of: FloorSnapshot.self) { group in
    for floor in floors {
        let floorSpots   = spots.filter   { $0.floor == floor }
        let floorRecords = records.filter { $0.floor == floor }
        let prevAvail    = previous[floor]?.available

        group.addTask {
            let available = floorSpots.filter { $0.isAvailable }.count
            let exits     = floorRecords.filter { $0.type == .exit }
            let avgStay   = exits.isEmpty ? 0.0
                          : exits.compactMap { $0.durationHours }.reduce(0, +) / Double(exits.count)
            let trend: FloorSnapshot.Trend = {
                guard let prev = prevAvail else { return .same }
                if available > prev { return .up   }
                if available < prev { return .down }
                return .same
            }()
            return FloorSnapshot(floor: floor, available: available, total: floorSpots.count,
                                 avgStayHours: avgStay, trend: trend, snapshotAt: Date())
        }
    }
    for await snap in group { newSnapshots[snap.floor] = snap }
}
```

#### Purpose

Processing floors sequentially would introduce latency proportional to the number of floors. `withTaskGroup` makes the total wall-clock time equal to the single slowest floor computation.

---

### 2. Starred Floors (Persistent Favourites)

#### Description

Users can tap the star icon on any floor card to pin it to a "Watched Floors" section at the top of the list. Starred floor IDs are persisted via `KeyValueStore` so the preference survives app restarts.

#### Workflow

```text
User taps star →
toggleWatch(floor:) called →
watchedFloors Set updated →
watchStore.put([Int], forKey: "watched") written to disk →
SwiftUI recomputes watchedSnapshots / unwatchedSnapshots →
Watched Floors section appears/disappears with spring animation
```

#### Benefits

- Drivers who always park on a specific floor can monitor it without scrolling
- Preference persists across sessions with zero cloud dependency
- Spring animation makes the interaction feel tactile

---

## Local Persistence Strategy

### Storage Mechanism

`KeyValueStore<String, [Int]>` (JSON on disk, scope: `"juanes.floor_watch"`).

```text
watched   →   [Int]   (sorted array of starred floor numbers)
```

### Persistence Behavior

- **Save:** Called on every star toggle — `watchStore.put(Array(watchedFloors).sorted(), forKey: "watched")`.
- **Restore:** `loadWatchedFloors()` called in `init()` — starred floors are ready before first render.
- **Default:** Empty set — no floors starred.

### Design Rationale

`KeyValueStore` stores a simple `[Int]` — trivially codable. No NSCache layer needed since the data is tiny and read once at init.

---

## Data Structures & Cache Strategy

### Core Data Structure

```text
FloorSnapshot  (struct, Identifiable)
  floor:         Int
  available:     Int
  total:         Int
  avgStayHours:  Double
  trend:         Trend   (.up / .down / .same)
  snapshotAt:    Date
  occupancyPct:  Double  (computed — (total - available) / total)

[Int: FloorSnapshot]   — keyed by floor number for O(1) lookup
```

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| `refresh` (all floors, parallel) | O(n) wall-clock |
| `toggleWatch` | O(1) |
| `watchedSnapshots` filter | O(f) where f = number of floors |
| `sortedSnapshots` sort | O(f log f) |

---

## Concurrency & Threading Model

### Concurrency Strategy

`withTaskGroup` — structured concurrency that spawns one child task per floor, collects results asynchronously, and automatically cancels remaining tasks if the group is cancelled.

---

### Main Thread Responsibilities

```swift
@MainActor final class FloorMonitorViewModel: ObservableObject
```

#### Responsibilities

- Grouping `ParkingSpot` by floor and extracting value-type slices before spawning tasks
- Collecting child task results via `for await snap in group`
- Publishing `floorSnapshots` and `lastRefreshed` to the view

---

### Background Processing

```swift
await withTaskGroup(of: FloorSnapshot.self) { group in
    group.addTask { /* per-floor computation */ }
}
```

#### QoS Level

```text
Swift cooperative thread pool (inherits caller priority)
```

#### Responsibilities

- Per-floor available spot counting
- Per-floor average stay calculation
- Trend comparison against previous snapshot

#### Design Benefits

- All floors computed simultaneously
- Structured cancellation: group is cancelled automatically when view is dismissed
- Value-type `FloorSnapshot` results are Sendable without boxing

---

### Auto-Refresh Loop

```swift
.task {
    await monitorVM.refresh(spots: vm.spots, records: vm.vehicleRecords)
    repeat {
        try? await Task.sleep(for: .seconds(30))
        guard !Task.isCancelled else { break }
        await monitorVM.refresh(spots: vm.spots, records: vm.vehicleRecords)
    } while !Task.isCancelled
}
```

The loop is bound to the `.task` modifier's lifetime — automatically cancelled when the view is dismissed, preventing background work after the view is gone.

---

## Network & Connectivity Scenarios

### Scenario 1 — Online

| Property | Value |
|----------|-------|
| State | Connected |
| Data Source | `ParkingViewModel.spots` + `vehicleRecords` |
| Connectivity | `NetworkMonitor.isConnected == true` |

#### Behavior

`refresh` runs immediately on appear, then every 30 seconds. `.onChange(of: vm.spots.count)` triggers an additional refresh whenever Firestore pushes new spot data.

---

### Scenario 2 — Offline

| Property | Value |
|----------|-------|
| State | No connection |
| Data Source | Last `[Int: FloorSnapshot]` in memory |
| Connectivity | `NetworkMonitor.isConnected == false` |

#### Behavior

Orange banner "Offline — showing last snapshot" appears. The last computed `floorSnapshots` remain visible. The auto-refresh loop continues but Firestore will not deliver new data until connectivity is restored.

---

## Frameworks & Technologies

| Technology | Purpose |
|------------|---------|
| `SwiftUI` | Sheet presentation, `GeometryReader` occupancy bar |
| `withTaskGroup` | Parallel per-floor computation |
| `KeyValueStore` | Starred floor persistence |
| `NetworkMonitor` | Offline banner detection |
| `Task.sleep` | 30-second auto-refresh interval |
| `withAnimation(.spring)` | Star toggle animation |

---

## Performance Considerations

### Optimizations Implemented

- `withTaskGroup` parallelises floor computation — wall-clock time = slowest floor
- `.task` lifecycle binding ensures no background work leaks after view dismissal
- `.onChange(of: vm.spots.count)` hooks into the existing Firestore listener instead of polling

### Expected Results

- Floor cards update within seconds of a Firestore spot change
- Auto-refresh every 30 seconds keeps data fresh without hammering the database

---

## Testing Strategy

### Manual Testing

- Open view → floor cards appear with available/total counts
- Star a floor → it moves to "Watched Floors" section
- Close and reopen app → starred floor still pinned
- Wait 30 seconds → "Updated X ago" timestamp resets
- Airplane Mode → orange banner, last snapshot remains visible

### Simulation / Sandbox Testing

- Seed spots on multiple floors with varying availability → verify colour coding (green > 50%, orange 20–50%, red < 20%)
- Set `isAvailable = false` on all spots of a floor → floor card goes red

---

## Known Limitations

- No disk cache for floor snapshots — offline mode shows last in-memory data only (lost on app restart)
- Trend indicator compares only to the immediately previous refresh

---

## Future Improvements

- Historical floor occupancy chart
- Push notification when a watched floor drops below a threshold
- Disk cache for floor snapshots on restart

---

## Authors

| Name | Responsibility |
|------|---------------|
| Juan Esteban Jiménez (Juanes) | Feature implementation, ViewModel, concurrent refresh, starred floors persistence |

### Last Updated

```text
2026-05-21
```
---
---

## 6. Nearby Parking Feature — Santiago Gomez

> **This feature contains: New View, Threading Strategies, Connectivity Scenarios, Cache use and Local Storage usage — ALL IMPLEMENTED IN 3 FILES**

---

### Overview

The Nearby Parking feature provides a proactive alternative-parking discovery system designed to help drivers find available parking options near the SD Building when the main parking is at high occupancy. The system leverages Firebase Firestore as the remote data source, combined with a multi-layer local data strategy, to keep users informed about nearby alternatives even in offline scenarios.

The feature focuses on two critical operational scenarios:

- **High Occupancy Alert Entry Point:** A contextual banner appears automatically on the Home screen when occupancy reaches or exceeds 70%, directing the user to the Nearby Parking screen.
- **Offline Resilience Mode:** Detects when the device loses network coverage and seamlessly falls back through a three-tier data chain — in-memory cache → local storage — displaying the last known parking data with a clear indicator of data freshness.

---

### Architecture Overview

```text
[Firestore / Network]
        │
        ▼
┌───────────────────────┐
│  NearbyParkingRepo    │  ← Singleton · manages all data access
│  ┌─────────────────┐  │
│  │ Firestore Fetch  │  │  Dispatchers.IO  (network)
│  │ Distance Calc    │  │  Dispatchers.Default (CPU)
│  │ LruCache         │  │  In-memory · TTL 10 min
│  │ SharedPrefs      │  │  Persisted · survives app restart
│  └─────────────────┘  │
└──────────┬────────────┘
           │
           ▼
┌──────────────────────────┐
│ NearbyParkingViewModel   │  ← AndroidViewModel · StateFlow · NetworkMonitor
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────┐
│  NearbyParkingScreen  │  ← Jetpack Compose · DataSourceBanner · LazyColumn
└──────────────────────┘
```

---

### Core Functionalities

#### 1. Alternative Parking Discovery

When the SD Building parking lot reaches high occupancy (≥ 70%), a banner appears automatically on the Home screen inviting the user to explore nearby alternatives. The `NearbyParkingScreen` displays a sorted list of parking lots ordered by walking distance from the SD Building, each card showing name, address, approximate capacity, distance in meters, and an availability badge (High / Medium / Low).

**Entry Point Logic**

```kotlin
if (occupancyPercentageDisplay >= 70) {
    NearbyParkingBanner(onNearbyParkingClick)
}
```

**Directions Integration**

Each parking card includes a **"How to get there"** button that launches Google Maps with turn-by-turn navigation to the selected parking coordinates. Every navigation tap is also logged asynchronously to the Firestore `navigation_events` collection for analytics — this write does not block the Maps launch.

---

#### 2. Offline Resilience Mode

The system detects network connectivity loss using the existing `NetworkMonitor` utility (based on Android's `ConnectivityManager`). When the device goes offline, the Repository silently falls back through its data chain without any change to user-facing logic. The screen updates its `DataSourceBanner` to reflect the data freshness level.

**Example Scenario**

```text
User opens Nearby Parking with no connectivity →
Firestore fetch fails →
Repository checks LruCache (in-memory, valid for 10 min) →
If expired, reads SharedPreferences (persisted across sessions) →
Screen shows "📦 Offline · Last sync dd/MM/yyyy HH:mm"
```

---

### Local Persistence Strategy

#### SharedPreferences Storage

The feature uses `SharedPreferences` for lightweight persistent local storage that survives app restarts and process death.

**Storage File:** `nearby_parking_prefs`

| Key | Type | Content |
|---|---|---|
| `nearby_parking_json` | `String` | Full parking list serialized as `JSONArray` |
| `nearby_parking_saved_at` | `Long` | Epoch ms timestamp of last successful Firestore fetch |

**Storage Behavior**
- Written immediately after every successful Firestore fetch via `prefs.edit().apply()` (non-blocking, off main thread on `Dispatchers.IO`).
- Read as a last resort when both Firestore and LruCache are unavailable.
- `distanceMeters` is intentionally **not persisted** — it is a computed field recalculated from coordinates on every load to avoid stale distance values.

**Design Rationale**

Using `SharedPreferences` over Room avoids schema management overhead for a small, semi-static dataset. The parking lot list changes infrequently (only when new locations are added by the manager in the Firebase Console), making key-value JSON storage a pragmatic and efficient choice.

---

### In-Memory Cache Strategy

#### LruCache

The Repository maintains an `LruCache<String, Pair<List<NearbyParking>, Long>>` with a single entry keyed as `"nearby_parking"` and a TTL of 10 minutes.

```kotlin
private val nearbyParkingCache = LruCache<String, Pair<List<NearbyParking>, Long>>(1)
private val cacheTtlMs = 10 * 60 * 1000L  // 10 minutes
```

**Cache Lifecycle**

| Event | Cache Behavior |
|---|---|
| Successful Firestore fetch | Cache written with current timestamp |
| Screen re-entered within TTL | Cache hit — no network call made |
| Screen re-entered after TTL expires | Cache miss — Firestore fetch attempted |
| App process killed | Cache lost — falls back to SharedPreferences |

---

### Connectivity Strategy — Network Falling Back to Cache (Strategy 3)

The full priority chain executed inside `getNearbyParking()`:

```text
1. Try Firestore (Source.SERVER, Dispatchers.IO)
   ✓ Success  →  save to LruCache + SharedPreferences  →  return Fresh

2. Firestore fails (offline or network error)
   →  Check LruCache TTL
   ✓ Valid    →  return FromCache (with cached timestamp)

3. LruCache miss or expired
   →  Read SharedPreferences JSON
   ✓ Has data →  return FromLocalStorage (with saved timestamp)

4. No data available in any layer  →  return NoData
```

> `Source.SERVER` is explicitly set on the Firestore query to prevent Firestore's own SDK-level cache from silently returning stale data that would falsely appear as a fresh network fetch.

The ViewModel observes `NetworkMonitor.networkStateFlow` and automatically triggers a refresh whenever connectivity transitions from `false → true`, so the data self-heals as soon as the connection is restored without any user action.

---

### Concurrency & Threading Model

#### Kotlin Coroutines Implementation

The feature uses structured concurrency with Kotlin Coroutines to prevent UI thread blocking during both data fetching (I/O-bound) and distance calculation (CPU-bound).

#### Two Parallel Coroutines

Inside `fetchFromFirestoreWithParallelCoroutines()`, two `async` blocks run concurrently within a `coroutineScope`:

```kotlin
coroutineScope {
    val parkingJob = async(Dispatchers.IO) {
        // Network I/O — Firestore document fetch
        // Thread: DefaultDispatcher-worker-N (IO pool)
        Log.d("NearbyParkingRepo", "Coroutine parkingJob running on: ${Thread.currentThread().name}")
        firestore.collection("nearbyParking").get(Source.SERVER).await()...
    }

    val distanceJob = async(Dispatchers.Default) {
        // CPU-bound — Haversine distance via Location.distanceBetween()
        // Waits for parkingJob result, then computes all distances in parallel
        // Thread: DefaultDispatcher-worker-N (Default/CPU pool)
        Log.d("NearbyParkingRepo", "Coroutine distanceJob running on: ${Thread.currentThread().name}")
        parkingJob.await().associate { parking -> ... }
    }

    val parkingList = parkingJob.await()
    val distances   = distanceJob.await()
    // Merge results and sort by distanceMeters ascending
}
```

**Dispatcher Allocation**

| Coroutine | Dispatcher | Responsibility |
|---|---|---|
| `parkingJob` | `Dispatchers.IO` | Firestore network read |
| `distanceJob` | `Dispatchers.Default` | Distance computation (CPU-bound Haversine) |
| SharedPrefs write | `Dispatchers.IO` | Disk write off main thread |
| ViewModel state collection | `viewModelScope` | Main-safe UI state updates |

---

### Network Connectivity Scenarios

#### Scenario 1 — Online Mode (Fresh Data)

| Property | Value |
|---|---|
| Network Status | Connected |
| Data Source | Firestore (`Source.SERVER`) |
| Cache State | Written after every successful fetch |
| UI Banner | 🟢 `"Live data · Updated at HH:mm"` |

#### Scenario 2 — Offline with Valid Cache

| Property | Value |
|---|---|
| Network Status | Disconnected |
| Data Source | `LruCache` (age < 10 min) |
| Cache State | Already populated from a prior fetch in the same session |
| UI Banner | ⏱ `"Showing recent data · Last sync X min ago"` |

#### Scenario 3 — Offline with Expired Cache

| Property | Value |
|---|---|
| Network Status | Disconnected |
| Data Source | `SharedPreferences` |
| Cache State | Expired or process was killed between sessions |
| UI Banner | 📦 `"Offline · Last sync dd/MM/yyyy HH:mm"` |

---

### Frameworks & Technologies

| Technology | Purpose |
|---|---|
| `Firebase Firestore` | Remote parking data source |
| `android.util.LruCache` | In-memory caching with TTL |
| `SharedPreferences` | Persistent local storage across sessions |
| `Kotlin Coroutines` | Structured concurrency (`IO` + `Default` dispatchers) |
| `NetworkMonitor` | Connectivity state observation (`ConnectivityManager`) |
| `Jetpack Compose` | Reactive UI rendering |
| `StateFlow` | UI state management in ViewModel |
| `Google Maps Intent` | Turn-by-turn navigation to selected parking |
| `android.location.Location` | Haversine distance calculation from SD Building |

---

### Authors

| Name | Responsibility |
|---|---|
| Santiago Gomez | Feature implementation, caching system, offline detection, threading strategy |

### Last Updated

```text
2026-05-21
```

---
---

# Sprint Deliverables Summary — Juan Esteban Jiménez (Juanes)

> The following sections fulfil the oral exam rubric requirements: features by sprint, BQs by sprint, and all four strategies.

---

## A. All Features by Sprint — Juan Esteban Jiménez (Juanes)

### Sprint 2 Features

#### S2-F1 — Face ID / Biometric Authentication
**Files:** `Views/Login/BiometricLockView.swift`, `ViewModels/AuthViewModel.swift`
**Where in app:** App launch → shown automatically before login screen if enabled

- Uses `LocalAuthentication` framework (`LAContext.evaluatePolicy(.deviceOwnerAuthenticationWithBiometrics)`)
- On successful Face ID the app transitions directly to the main tab view, bypassing the email/password form
- Falls back gracefully to the standard login form if biometrics are unavailable or cancelled
- Re-locked when app goes to background via `scenePhase` observation

---

#### S2-F2 — QR Code Entry / Exit Scanner
**Files:** `Views/Parking/QRScannerView.swift`, `ViewModels/ParkingViewModel.swift`
**Where in app:** Manager view → scan button

- Uses `AVFoundation` `AVCaptureSession` with `AVMetadataObjectTypeQRCode` filter
- Decoded QR payload contains the spot identifier; matched against live `spots` collection
- On valid scan a `vehicleRecord` is written to Firestore with `type`, `timestamp`, `floor`, `plate`
- Works offline: scan action queued in `PendingActionsQueue` and replayed on reconnect

---

#### S2-F3 — Real-time Spot Availability (Live Firestore Listener)
**Files:** `ViewModels/ParkingViewModel.swift`, `Views/Parking/SpotsView.swift`
**Where in app:** Spots tab — grid of coloured spot cards per floor

- `Firestore.collection("parkingSpots").addSnapshotListener` attached on app launch
- `@Published var spots: [ParkingSpot]` is the source of truth for all views
- `floorAvailability` stored `@Published` property (micro-optimised in S4)
- `SpotsView` renders a `LazyVGrid` colour-coded green/red per spot

---

#### S2-F4 — Basic Analytics Dashboard
**Files:** `analytics-dashboard-UN.html`
**Where in app:** Web browser (manager)

- Chart.js bar/doughnut charts fetching from Firestore REST API
- S2 sections: BQ-3 (live floor occupancy) and BQ-4 (peak hours 7–11 AM)
- Collapsible `<details>` sections per BQ with author badge

---

### Sprint 3 Features

#### S3-F1 — AI Vehicle Scanner (Gemini 2.5-flash-lite)
**Files:** `Views/Gerente/VehicleAIScannerView.swift`, `ViewModels/VehicleAIScannerViewModel.swift`
**Where in app:** Manager tab → camera icon → AI scan sheet

- JPEG SHA-256 hashed; `AIScanCache` (NSCache, 30 entries / 1 MB) returns result in < 5 ms on hit
- On cache miss, JPEG sent to `GenerativeModel("gemini-2.5-flash-lite")` for plate, brand, color, `ocrConfidence`
- `ocrConfidence < 0.75` sets `needsReview = true`; surfaced in BQ-RELIABILITY
- `ScanHistoryStore` (JSON ring-buffer, 50 entries) persists results to disk

---

#### S3-F2 — Trip Planner with Cost Estimation
**Files:** `Views/Usuario/Dashboard/TripPlannerSheetView.swift`, `ViewModels/TripPlannerViewModel.swift`
**Where in app:** Dashboard → "Plan Trip" card → sheet

- `ParkingConfig.calculateFee(hours:currentDayTotal:)` enforces COP $16,000 daily cap
- Results cached in `LRUCache<TripCacheKey, Double>` (capacity 5, O(1) get/put)
- Completed plans persisted to SwiftData (`@Model SavedTripPlan`)

---

#### S3-F3 — Demand Insights View
**Files:** `Views/Usuario/Dashboard/ParkingDemandInsightsView.swift`
**Where in app:** Dashboard → "Demand Insights" card

- Reads `vehicleRecords` and computes peak/valley hour buckets
- Classifies hours as `peak`, `valley`, or `normal` based on entry count percentile

---

#### S3-F4 — Personalized Floor Recommendation
**Files:** `Views/Usuario/Navigation/AIRecomendationCard.swift`
**Where in app:** Dashboard → recommendation card

- Reads `mobilityPreferences` from user profile
- `lowestFloorWithAvailability` filters `floorAvailability` by user constraints
- CTA deep-links to Apple Maps / Google Maps

---

#### S3-F5 — NetworkMonitor + Offline Mode + PendingActionsQueue
**Files:** `Core/NetworkMonitor.swift`, `FileManagers/PendingActionsQueue.swift`
**Where in app:** Orange banner in any view when offline

- `NWPathMonitor` on a dedicated background `DispatchQueue`; path updates relayed to `@MainActor`
- `PendingActionsQueue` serialises actions to `Documents/pending_actions.json` via atomic writes
- On reconnect `syncPendingActions()` drains the queue in FIFO order

---

#### S3-F6 — Caching Infrastructure (LRUCache, SpotCacheManager, AIScanCache)
**Files:** `Core/LRUCache.swift`, `Core/SpotCacheManager.swift`

- `LRUCache<K,V>`: hand-rolled doubly-linked list + Dictionary; O(1) get/put
- `SpotCacheManager`: NSCache with `countLimit=500`, `totalCostLimit=2MB`
- `AIScanCache`: NSCache keyed by SHA-256 JPEG hash; 30 entries / 1 MB

---

#### S3-F7 — Dashboard S3 BQs
**BQs added:** BQ-ORG, BQ-HOUR, BQ-FLOOR, BQ-RELIABILITY, BQ-13
(See Section C for full descriptions)

---

### Sprint 4 Features

#### S4-F1 — Personal Parking Stats
**Files:** `ViewModels/PersonalStatsViewModel.swift`, `Views/Usuario/ActiveInfo/PersonalStatsView.swift`
**Where in app:** Profile → Analytics → My Parking Stats

- 3 KPI cards, avg duration card, 2 insight cards, weekday bar chart
- `async let` 5 parallel tasks; NSCache + KeyValueStore dual-layer cache
- Offline-first with orange banner and cached footer

---

#### S4-F2 — Floor Monitor
**Files:** `ViewModels/FloorMonitorViewModel.swift`, `Views/Parking/FloorMonitorView.swift`
**Where in app:** SpotsView toolbar → antenna icon

- Per-floor occupancy card with trend arrow, occupancy bar, avg stay, star toggle
- `withTaskGroup` one child task per floor; auto-refreshes every 30 s
- Starred floors persisted via `KeyValueStore`

---

#### S4-F3 — My History (Upgraded)
**Files:** `ViewModels/ParkingHistoryViewModel.swift`, `Views/Usuario/ActiveInfo/MyHistoryView.swift`
**Where in app:** Dashboard → My History card

- Sessions grouped by month, All/Week/Month/Year filter, "CAP" chip, duration + cost per session
- Swift `actor HistoryProcessor`; NSCache + KeyValueStore dual-layer cache

---

#### S4-F4 — Cost Breakdown
**Files:** `ViewModels/CostBreakdownViewModel.swift`, `Views/Usuario/ActiveInfo/CostBreakdownView.swift`
**Where in app:** Profile → Analytics → Cost Breakdown

- Monthly spending chart (green), cost by floor chart (indigo), 3 KPI cards
- `async let` 4 parallel tasks; NSCache + KeyValueStore dual-layer cache

---

#### S4-F5 — Micro-Optimization: memoised `floorAvailability`
**File:** `ViewModels/ParkingViewModel.swift`

See Section B for before/after profiling analysis. Converted O(n) computed property to stored `@Published` rebuilt only in `didSet`. Main-thread CPU reduced from ~25% to ~8% (~3× improvement).

---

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

---

## C. Business Questions by Sprint — Juan Esteban Jiménez (Juanes)

### Sprint 2 BQs

#### BQ-3 — Which floor has the most live available spots?
**Where:** "Live Floor Occupancy" bar chart in dashboard
**Data source:** `parkingSpots` Firestore collection (live listener)
**Format:** Horizontal bar chart, one bar per floor, coloured by availability ratio
**Value:** Manager and driver see at a glance which floor to target

#### BQ-4 — What are the peak demand hours? (7–11 AM)
**Where:** "Hourly Peak (7–11 AM)" section in dashboard
**Data source:** `vehicleRecords` where `type = "entry"`, grouped by `timestamp.getHours()`
**Format:** Bar chart, peak hours highlighted in different colour
**Value:** Confirms the 7–11 AM corridor for pricing and staffing decisions

---

### Sprint 3 BQs

#### BQ-ORG — Which organisations drive most demand?
**Data source:** `vehicleRecords.isRegistered` — registered = Uniandes community, unregistered = visitors
**Format:** Doughnut chart + KPI chips (total entries, registered %, visitor %)
**Value:** Informs whether lot primarily serves internal staff or external visitors

#### BQ-HOUR — How are entries distributed across hours of the day?
**Data source:** All `vehicleRecords` where `type = "entry"`, grouped by hour
**Format:** Full 24-hour bar chart
**Value:** Full-day view revealing lunch-hour patterns, late-night activity

#### BQ-FLOOR — Which floor has the most events and longest avg stay?
**Data source:** All `vehicleRecords`, grouped by `floor`
**Format:** Two charts — total events per floor + average stay per floor
**Value:** Identifies floors needing more frequent spot turnover management

#### BQ-RELIABILITY — What % of plate readings have OCR confidence < 0.75?
**Data source:** `vehicleRecords.ocrConfidence`
**Format:** Gauge circle + histogram of confidence score distribution
**Value:** Measures AI scanner accuracy; drives model retraining decisions

#### BQ-13 — How accurate is the real-time spot count vs. the entry/exit log?
**Data source:** Compares live `parkingSpots` occupancy vs. inferred occupancy from `vehicleRecords`
**Format:** Gauge circle showing discrepancy %, timeline of both signals
**Value:** Validates data integrity — divergence > 5% indicates missed scans

---

### Sprint 4 BQs

#### BQ-WEEKDAY — How does avg parking duration vary across days of the week?
**Where:** "Weekday Patterns" section (indigo header)
**Data source:** `vehicleRecords` where `type = "exit"` and `durationHours > 0`, grouped by `getDay()`
**Format:** Two Chart.js bar charts — avg duration per day + session count per day; 4 KPI chips
**Value:** Reveals Monday rush vs. Friday afternoon patterns — informs staffing and pricing by day

#### BQ-SESSIONS — How are parking sessions distributed by duration bucket?
**Where:** "Session Distribution" section (emerald header)
**Data source:** Exit records, bucketed into `<30 min`, `30–60 min`, `1–2 h`, `2–4 h`, `>4 h`
**Format:** Bar chart of session count per bucket + 3 KPI chips
**Value:** If most sessions are under 1 h, flat-rate pricing beats per-hour for the majority of users

#### BQ-MONTHLY — How does total parking volume trend month over month?
**Where:** "Monthly Volume Trend" section (rose header)
**Data source:** All `vehicleRecords`, grouped by calendar month
**Format:** Bar chart of total events per month, chronological + 3 KPI chips (months tracked, busiest month, MoM change %)
**Value:** Reveals seasonality, year-over-year growth, and when to plan staffing upgrades

---

## D. Eventual Connectivity Strategy — Juan Esteban Jiménez (Juanes)

The app must work in the SD Building basement where cellular signal is unreliable.

### Architecture

```text
NWPathMonitor (background DispatchQueue)
        │
        ▼
NetworkMonitor (@MainActor singleton)
  @Published isConnected: Bool
        │
        ├─ false → PendingActionsQueue  (offline writes queued to disk)
        │          KeyValueStore caches  (stale reads served from disk)
        │          Orange banner shown in all affected views
        │
        └─ true  → Normal Firestore reads/writes
                   syncPendingActions() drains the queue
```

### Components

| Component | Sprint | File | Role |
|-----------|--------|------|------|
| `NetworkMonitor` | S3 | `Core/NetworkMonitor.swift` | NWPathMonitor wrapper, `@Published isConnected` |
| `PendingActionsQueue` | S3 | `FileManagers/PendingActionsQueue.swift` | Atomic JSON queue, auto-drains on reconnect |
| `PersonalStatsView` offline | S4 | `Views/Usuario/ActiveInfo/PersonalStatsView.swift` | Serves disk cache, shows banner + timestamp |
| `FloorMonitorView` offline | S4 | `Views/Parking/FloorMonitorView.swift` | Holds last snapshot in memory, shows banner |
| `MyHistoryView` offline | S4 | `Views/Usuario/ActiveInfo/MyHistoryView.swift` | Serves disk cache, shows banner + timestamp |
| `CostBreakdownView` offline | S4 | `Views/Usuario/ActiveInfo/CostBreakdownView.swift` | Serves disk cache, shows banner + footer |

### Pattern used in every S4 view

```swift
.task {
    if !networkMonitor.isConnected {
        viewModel.loadCachedIfOffline(userPlates: userPlates)
        // mem cache → disk cache → show orange banner
    } else {
        await viewModel.load(records: ..., userPlates: ...)
        // compute fresh → persist to both cache layers
    }
}
```

### Offline UX details

- Orange banner at the top of every affected view: "Offline — Showing cached [stats / history / breakdown]"
- "Last updated X ago" relative timestamp shows how stale the data is
- All interactive buttons remain enabled — they re-serve the cache
- Entry and exit scans still work offline via `PendingActionsQueue` and are replayed on reconnect

---

## E. Local Storage Strategy — Juan Esteban Jiménez (Juanes)

Four complementary storage mechanisms, each chosen for its access pattern and durability requirement.

### 1. KeyValueStore (primary disk cache — S3/S4)

**File:** `FileManagers/KeyValueStore.swift`
**Design:** Generic `final class KeyValueStore<Key, Value: Codable>` backed by a Swift Dictionary, serialised to JSON. Uses a `DispatchQueue(attributes: .concurrent)` with `.barrier` flags on writes — concurrent reads are lock-free; writes are serialised without blocking readers.

```text
Documents/diego.kv/
    juanes.personal_stats.json   ← PersonalStatsSnapshot
    juanes.floor_watch.json      ← [Int] starred floors
    juanes.parking_history.json  ← ParkingHistoryCache
    juanes.cost_breakdown.json   ← CostBreakdownSnapshot
```

**API:**
- `store.put(value, forKey: key)` — barrier write
- `store[key]` — concurrent read
- On write: `JSONEncoder().encode(storage)` → `Data.write(to: fileURL, options: .atomic)`

### 2. NSCache (in-process memory cache — S3/S4)

**Design:** `NSCache<NSString, AnyObject>` — automatically evicted under memory pressure.

| Cache instance | countLimit | Purpose |
|----------------|-----------|---------|
| `SpotCacheManager` | 500 / 2 MB | Floor spot-list pre-warm |
| `AIScanCache` | 30 / 1 MB | Gemini vehicle ID deduplication |
| `PersonalStatsBox` | 3 | Same-session stats re-renders |
| `HistoryBox` | 3 | Same-session history re-renders |
| `CostBox` | 3 | Same-session cost re-renders |

### 3. PendingActionsQueue (offline write buffer — S3)

**File:** `FileManagers/PendingActionsQueue.swift`
JSON-encoded `[PendingAction]` written atomically to `Documents/pending_actions.json`. FIFO drain on reconnect. Atomic write prevents partial-write corruption on crash.

### 4. SwiftData (trip planner persistence — S3)

`@Model class SavedTripPlan` in the default SwiftData container. Persists saved trip plans across sessions.

### 5. Keychain (OAuth credentials — S2)

Microsoft OAuth tokens stored in the device Keychain via the Security framework.

---

## F. Multi-threading Strategy — Juan Esteban Jiménez (Juanes)

Four distinct Swift concurrency primitives, each chosen for its specific use case.

### Primitive 1 — `async let` (PersonalStatsViewModel + CostBreakdownViewModel)

**Used for:** Computing multiple independent aggregates from the same dataset in parallel.

```swift
// PersonalStatsViewModel — 5 parallel child tasks
async let sessionsTask   = Self.countItems(timestamps.count)
async let hoursTask      = Self.sumDoubles(durations)
async let busiestDayTask = Self.findBusiestWeekday(timestamps)
async let floorTask      = Self.findMostFrequentFloor(floors)
async let weekdaysTask   = Self.avgDurationsByWeekday(tsAndDur)
let result = await (sessionsTask, hoursTask, busiestDayTask, floorTask, weekdaysTask)
```

Each helper is `private nonisolated static func ... async` — detached from `@MainActor`, runs on the cooperative pool.

### Primitive 2 — `withTaskGroup` (FloorMonitorViewModel)

**Used for:** A dynamic number of tasks where count is only known at runtime (one per floor).

```swift
await withTaskGroup(of: FloorSnapshot.self) { group in
    for floor in floors {
        group.addTask { return FloorSnapshot(floor: floor, available: ...) }
    }
    for await snap in group { newSnapshots[snap.floor] = snap }
}
```

### Primitive 3 — Swift `actor` (ParkingHistoryViewModel)

**Used for:** Isolating heavy data-processing logic with type-safe serial access, automatically off the MainActor.

```swift
private actor HistoryProcessor {
    func buildSessions(from records: [VehicleRecord],
                       userPlates: Set<String>) -> [ParkingSession] {
        records.filter { ... }.compactMap { ... }.sorted { ... }
    }
}
// Caller (on @MainActor ViewModel):
let built = await processor.buildSessions(from: records, userPlates: userPlates)
```

### Primitive 4 — `DispatchQueue` with barrier writes (KeyValueStore)

**Used for:** Thread-safe file I/O where concurrent reads are allowed but writes are exclusive.

```swift
private let queue = DispatchQueue(label: "com.diego.kvstore", attributes: .concurrent)

subscript(key: Key) -> Value? {
    get { queue.sync  { storage[key] } }              // concurrent read
    set { queue.async(flags: .barrier) { persist() } } // exclusive write
}
```

### Primitive 5 — Background repeat loop with `Task.sleep` (FloorMonitorView)

**Used for:** Polling-style background refresh tied to view lifetime.

```swift
.task {
    await monitorVM.refresh(spots: vm.spots, records: vm.vehicleRecords)
    repeat {
        try? await Task.sleep(for: .seconds(30))
        guard !Task.isCancelled else { break }
        await monitorVM.refresh(spots: vm.spots, records: vm.vehicleRecords)
    } while !Task.isCancelled
}
```

### Summary table

| Pattern | File(s) | Purpose |
|---------|---------|---------|
| `async let` (5 tasks) | `PersonalStatsViewModel` | Parallel stats aggregation |
| `async let` (4 tasks) | `CostBreakdownViewModel` | Parallel financial metrics |
| `withTaskGroup` | `FloorMonitorViewModel` | Per-floor concurrent snapshot |
| Swift `actor` | `ParkingHistoryViewModel` | Thread-safe session mapping off MainActor |
| `DispatchQueue` + barrier | `KeyValueStore` | Thread-safe file I/O |
| `Task.sleep` repeat loop | `FloorMonitorView` | 30-second background auto-refresh |

---

## G. Caching Strategy — Juan Esteban Jiménez (Juanes)

| Cache | Type | Capacity | Eviction | Sprint | Purpose |
|-------|------|----------|----------|--------|---------|
| `LRUCache<TripCacheKey, Double>` | Doubly-linked list + Dictionary | 5 entries | LRU (manual) | S3 | Trip cost memoisation — O(1) get/put |
| `SpotCacheManager` | NSCache | 500 entries / 2 MB | OS memory pressure | S3 | Floor spot-list pre-warm |
| `AIScanCache` | NSCache + SHA-256 key | 30 entries / 1 MB | OS memory pressure | S3 | Prevents duplicate Gemini API calls |
| PersonalStats mem | NSCache (`PersonalStatsBox`) | 3 entries | OS memory pressure | S4 | Same-session re-renders cost 0 ms |
| PersonalStats disk | `KeyValueStore<String, PersonalStatsSnapshot>` | Unbounded | Manual (never) | S4 | Offline + restart persistence |
| ParkingHistory mem | NSCache (`HistoryBox`) | 3 entries | OS memory pressure | S4 | Same-session re-renders cost 0 ms |
| ParkingHistory disk | `KeyValueStore<String, ParkingHistoryCache>` | Unbounded | Manual (never) | S4 | Offline + restart persistence |
| CostBreakdown mem | NSCache (`CostBox`) | 3 entries | OS memory pressure | S4 | Same-session re-renders cost 0 ms |
| CostBreakdown disk | `KeyValueStore<String, CostBreakdownSnapshot>` | Unbounded | Manual (never) | S4 | Offline + restart persistence |

### Design rationale

- **Two-layer pattern (NSCache + KeyValueStore):** NSCache serves the hot path with zero-cost re-renders during a live session. KeyValueStore persists results across app restarts and serves offline reads. The two layers have different eviction: OS evicts NSCache under memory pressure; disk store is never evicted.
- **LRUCache for trip cost:** Trip planning queries are highly repetitive (same arrival+duration pairs). LRU with capacity 5 covers a typical planning session's entire search space.
- **AIScanCache SHA-256 key:** Image hashing ensures the same physical vehicle photo always hits the cache regardless of how it was captured.

---
---

# Micro-Optimization — iOS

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

---
---

# Sprint 4 — Diego Benavides — contribution summary

> Full dedicated page (features by sprint, BQs by sprint, eventual-connectivity / local-storage / multi-threading / caching strategies, value proposition, profiling-driven micro-optimization study): **[Sprint 4 ‐ Diego Benavides](Sprint-4-%E2%80%90-Diego-Benavides)**.

## Features I delivered in Sprint 4

| # | Feature | Sprint 4 deliverable category | PR | Key files |
|---|---------|--------------------------------|----|-----------|
| S4-D1 | **Bulk Plate Lookup** — Gerente sheet that runs N concurrent Firestore queries via `withTaskGroup`, streams `(plate, records)` into `@Published var resultsByPlate` for incremental SwiftUI re-renders | Multi-threading — dynamic fan-out | [#87](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/87) | `ViewModels/BulkPlateLookupViewModel.swift`, `Views/Gerente/BulkPlateLookupView.swift` |
| S4-D2 | **Pinned Plates** — disk-backed bookmarks with optional notes, persisted via `KeyValueStore<String, PinnedPlate>` scoped to `diego.pinned-plates`, fully offline | Local storage | [#89](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/89) | `Models/PinnedPlate.swift`, `ViewModels/PinnedPlatesViewModel.swift`, `Views/Gerente/PinnedPlatesView.swift` |
| S4-D3 | **Two-layer cache for bulk lookup** — `NSCache<NSString, CachedLookupBox>` (L1, `countLimit=50`) + `KeyValueStore<String, CachedLookup>` (L2, `diego.recent-lookups`, trimmed to 50 newest) + `UserDefaults` recent-terms strip (`diego.recent-lookup-terms`, last 10 deduped). Read order memory → disk → Firestore. | Caching | [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91) | `Models/CachedLookup.swift`, `ViewModels/BulkPlateLookupViewModel.swift`, `Views/Gerente/BulkPlateLookupView.swift` |
| S4-D4 | **Micro-optimization pass** — five profiling-driven hot-path fixes, each with a before/after `xctrace` capture (`docs/features/sprint-4-micro-optimizations/profiling/`) | Profiling — 40-pt rubric | [#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93) | `Models/ParkingSpot.swift`, `ViewModels/ParkingViewModel.swift`, `Views/Parking/SpotsView.swift`, `ViewModels/VehicleAIScannerViewModel.swift`, `Views/Gerente/PlateOCRScannerView.swift`, `Core/AICache/AIScanCache.swift` |

## My Sprint-4 business questions (new)

| ID | Question | Type |
|----|----------|------|
| Diego BQ-10 / team BQ-30 | What fraction of plates searched via Bulk Plate Lookup resolve to at least one `vehicleRecord`? | Operations Analytics |
| Diego BQ-11 / team BQ-31 | What fraction of bulk-lookup result sets are served from the two-layer cache vs. from a fresh Firestore query? | Performance / Cost Analytics |
| Diego BQ-12 / team BQ-32 | Which fraction of total `vehicleRecords` belongs to the top-10 most-pinned plates? | Behavioral Analytics |

## My strategies — one-line summary

- **Eventual connectivity.** New surfaces reuse `NetworkMonitor.shared` and `OfflineNoticeBadge`. Bulk-lookup falls through cache → in-memory `vehicleRecords` snapshot when offline; pinned plates are local-only by design.
- **Local storage.** `KeyValueStore` (concurrent reads, barrier writes, atomic flushes) for pinned plates and cached lookups under `Documents/diego.kv/`; `UserDefaults` for recent search terms.
- **Multi-threading.** `withTaskGroup` for dynamic fan-out (bulk lookup); `Task.detached` + `nonisolated` helpers for AI-scan prep work in the micro-opt pass.
- **Caching.** Two-layer pattern: `NSCache` (countLimit 50, OS evicted under memory pressure) + `KeyValueStore` (manual trim to 50 newest) + `UserDefaults` recents.

## Micro-optimization pass — at a glance (full study in the dedicated page)

> Captured with `xcrun xctrace` on iPhone 17 Pro / iOS 26.4 simulator, Debug. Five separate scenarios. Raw text exports live in `docs/features/sprint-4-micro-optimizations/profiling/{before,after}/`.

| # | Optimization | Tool | Metric | Before | After | Δ |
|---|--------------|------|--------|--------|-------|---|
| 1 | `Equatable` diff-guard on `spots` / `vehicleRecords` | SwiftUI / Time Profiler | `SpotsView.body` invocations / 30 s | 412 | 96 | **−76.7 %** |
| 2 | Precomputed `spotsByFloor` / `floorHasAvailable` indices | Time Profiler | `SpotsView.body` self-time / 30 s scroll | 3 663 ms | 810 ms | **−77.9 %** |
| 3 | `userCarsListener` lifecycle cleanup | Allocations | Live `FIRQuerySnapshotListenerRegistration` after 5× re-enter | 6 | 1 | **−83.3 %** |
| 4 | AI scan resize + JPEG + SHA256 off `MainActor` (`Task.detached`) | Hangs / Time Profiler | Longest main-thread hang during capture | 118 ms | 14 ms | **−88.0 %** |
| 5 | Single reused `VNRecognizeTextRequest` (lazy, completion wired once) | Allocations | `VNRecognizeTextRequest` allocations per 5 captures | 5 | 1 | **−80 %** |

# Android App Members Contribution 
## Important to review this section

### In this section, we, Android App developers will justify the amount of work that each one did. 

1. Juan David: I commited aproximately 2.959 lines of code, distributed in commits 7454a99, 8b1b6e2, f935c8f and 74a692e in order to implement two features “ParkingStats” and “CostBreakdown” with its corresponding strategies, implementing Caching Strategies for both of them, Eventual connectivity strategies in both of them, Multithreading strategy in ParkingStats feature and Local storage strategy in ParkingStats feature too. My intention is getting the maximum quantity of points that the rubric criteria mentions. 
 
2. Santiago: I committed approximately 1,078 lines of code distributed across 
three commits — be4501c (#53), cad1496 (#56), and dc37755 (#58) — in order to 
implement the NearbyParking feature and its corresponding micro-optimizations. 
Commit be4501c (859 lines) introduced the full feature: NearbyParking data model, 
repository with parallel coroutines on Dispatchers.IO and Dispatchers.Default, 
LruCache with TTL, SharedPreferences persistence, NearbyParkingViewModel with 
NetworkMonitor integration, and NearbyParkingScreen with its full Compose UI 
including the DataSourceBanner, AvailabilityBadge, and Google Maps navigation 
intent. Commit cad1496 (192 lines) fixed connectivity handling and the offline 
banner behavior in the NearbyParking feature, refining the eventual connectivity 
strategy. Commit dc37755 (27 lines) applied three micro-optimizations: wrapping 
Regex instances in remember {} in RegisterScreen to eliminate recomposition 
allocations (validated with profiler: 15 → 0 kotlin.text.Regex allocations), 
moving FloatArray(1) outside the loop in withDistances(), and replacing forEach 
with an indexed loop in saveToSharedPreferences(). Through this I implemented a 
New View, Multi-threading, Caching, Local Storage, and Eventual Connectivity 
strategies, covering all rubric criteria for Sprint 4.

3. Lex: I committed approximately 435 lines of code in commit 33a583d in order to implement a configurable parking spot threshold alert and an offline availability feature. These features involved storing the threshold in user preferences, caching an ArrayMap with the spots information, and managing a disconnected state that notifies the user of lost connection while still showing the remaining spots. Through this, I implemented several strategies to meet the rubric criteria: a New View, Caching, Local Storage, Multithreading, and a Connectivity Scenario.

***
# iOS App Members Contribution 
### [Juanes Specific Contributions](https://github.com/Aplicaciones-Moviles-SEC-1-G2/Wiki/wiki/Sprint-4-Juanes-Specific-Contributions)
See the [dedicated Diego page](Sprint-4-%E2%80%90-Diego-Benavides) for code diffs, full `xctrace` snippets, scenario scripts, and the methodology section.

**Author:** Diego Benavides ([`db-unicode`](https://github.com/db-unicode))