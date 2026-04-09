# Important Links
1. [Swift Repo](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking)
2. [Kotlin Repo](https://github.com/Aplicaciones-Moviles-SEC-1-G2/kotlin-sd-smart-parking)
3. [Ethics Video](https://uniandes-my.sharepoint.com/:v:/g/personal/dj_benavides_uniandes_edu_co/IQCHkhgXATWuS5r6uMUXbhIrAaEJmSmHXNouxg3JStEZRCU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=lplAEt)
4. [Swift Sprint 2 Release](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/releases/tag/v1.0.0)
5. [Kotlin Sprint 2 Release](https://github.com/Aplicaciones-Moviles-SEC-1-G2/kotlin-sd-smart-parking/releases/tag/v1.0.0)
6. [Swift App Report](https://github.com/user-attachments/files/26153444/App_Report_Telegram_v3.pdf)
7. [Kotlin App Report](https://github.com/user-attachments/files/26153992/APP.REPORT.-.SPRINT.2.pdf)



# Sprint 2 – Wiki Deliverables

## Table of Contents

- [1. Business Questions (BQs)](#1-business-questions-bqs)
- [2. Analytics Pipeline (AP)](#2-analytics-pipeline-ap)
- [3. Architectural Design (AD)](#3-architectural-design-ad)
  - [3.1 High-Level Architecture](#31-high-level-architecture)
  - [3.2 Design Patterns](#32-design-patterns)
  - [3.3 Mobile Layer Architecture (MVVM)](#33-mobile-layer-architecture-mvvm)
  - [3.4 Backend & Data Architecture](#34-backend--data-architecture)
  - [3.5 Authentication Flow](#35-authentication-flow)
  - [3.6 Architectural Tactics](#36-architectural-tactics)
- [4. Implemented Features (IF)](#4-implemented-features-if)
  - [4.1 Feature Inventory](#41-feature-inventory)
  - [4.2 Viva Voce Feature Mapping](#42-viva-voce-feature-mapping)

---

## 1. Business Questions (BQs)

The following business questions are selected from the Sprint 1 deliverable for implementation in this sprint. They are prioritized based on data availability from currently integrated services (Firebase Firestore, Firebase Auth, device sensors) and their direct mapping to implemented features.

| ID | Business Question | Type | Rationale / Sprint 2 Comment |
|----|-------------------|------|-------------------------------|
| BQ-3 | What is the probability that a user arriving at the SD building will find an available parking spot within 10 minutes? | Type 2 – User Experience | Implemented via the real-time occupancy dashboard. The app fetches live `parkingSpots` data from Firestore and displays current availability per floor, enabling users to assess their chances before arriving. |
| BQ-4 | What is the optimal departure window that maximizes a user's success of parking between 7–9 AM? | Type 2 – User Experience | Supported by logging parking spot state transitions in Firestore. Historical occupancy patterns can be computed via batch queries on the `parkingSpots` collection's timestamp-based snapshots. |
| BQ-5 | At what queue time threshold (>15 min) should the app recommend users to desist from driving to the SD building? | Type 2 – User Experience | Context-aware navigation computes real-time ETA and distance to destination. When combined with occupancy data, the app can trigger a desist recommendation if estimated wait exceeds the threshold. |
| BQ-6 | At what distance should dynamic queue alerts notify en-route users about congestion changes? | Type 2 – User Experience | The GPS-based navigation (CoreLocation on iOS, FusedLocationProvider on Android) continuously tracks user distance. Alerts can fire at configurable geofence radii based on this telemetry. |
| BQ-10 | What are the most and least used screens by average dwell time? | Type 5 – Multiple (Telemetry + UX) | Firebase Analytics screen_view events are captured on both platforms. Dwell time per screen is derivable from session data and used to optimize UI layout and feature discoverability. |
| BQ-13 | Are the displayed available spot counts and queue estimates accurate in real-time? | Type 5 – Multiple (Telemetry + Features) | Validated by comparing Firestore snapshot data against physical spot state. The Firestore `addSnapshotListener` (Android) and real-time observers (iOS) ensure the app reflects the latest backend state. |

> **Feedback note:** BQ-1 (average data retrieval time from sensors) and BQ-2 (crash-causing features) from Sprint 1 are deferred to Sprint 3, as they require a dedicated observability layer (e.g., Firebase Performance Monitoring, Crashlytics) that is not yet instrumented. The focus for Sprint 2 is on user-facing Type 2 questions that directly align with implemented navigation and availability features.

---

## 2. Analytics Pipeline (AP)

### Pipeline Overview

The analytics pipeline is designed to capture data from three sources — **device sensors**, **user interactions**, and **backend state** — and funnel them through Firebase services for storage, real-time delivery, and batch analysis.

```mermaid
flowchart TB
    subgraph Mobile["Mobile Clients"]
        iOS["iOS App\n(Swift / SwiftUI)"]
        Android["Android App\n(Kotlin / Jetpack Compose)"]
    end

    subgraph Sensors["Device Sensors"]
        GPS["GPS\n(CoreLocation / FusedLocation)"]
        Camera["Camera\n(AVFoundation QR Scanner)"]
        Compass["Magnetometer + Accelerometer\n(SensorManager)"]
        Biometric["Face ID / Touch ID\n(LocalAuthentication)"]
    end

    subgraph Firebase["Firebase Platform"]
        Auth["Firebase Authentication\n(Email, Google, Biometric)"]
        Firestore["Cloud Firestore\n(Real-time Database)"]
        Analytics["Firebase Analytics\n(Event Logging)"]
        Crashlytics["Firebase Crashlytics\n(Error Tracking)"]
    end

    subgraph Collections["Firestore Collections"]
        Users["users/\n{name, email, role, cars[]}"]
        Config["config/parking\n{floors, spotsPerFloor, rates}"]
        Spots["parkingSpots/\n{floor, number, isOccupied, timestamp}"]
        Records["vehicleRecords/\n{plate, entry, exit, spotId, confidence}"]
    end

    subgraph Analysis["Analytics & Reporting"]
        Dashboard["Manager Reports View\n(In-App Analytics)"]
        BQEngine["Business Questions Engine\n(Firestore Queries + Aggregation)"]
    end

    Sensors --> Mobile
    iOS --> Auth
    Android --> Auth
    iOS --> Firestore
    Android --> Firestore
    iOS --> Analytics
    Android --> Analytics

    Auth --> Users
    Firestore --> Collections
    Collections --> BQEngine
    Analytics --> BQEngine
    BQEngine --> Dashboard
    Crashlytics --> BQEngine

    style Firebase fill:#FFF3E0,stroke:#FF9800
    style Mobile fill:#E3F2FD,stroke:#2196F3
    style Sensors fill:#E8F5E9,stroke:#4CAF50
    style Analysis fill:#F3E5F5,stroke:#9C27B0
```

### Pipeline Description

| Stage | Component | Technology | Purpose |
|-------|-----------|------------|---------|
| **Collection** | Device sensors | CoreLocation, AVFoundation, SensorManager, LocalAuthentication | Capture GPS coordinates, QR codes, compass bearing, and biometric events |
| **Ingestion** | Firebase SDKs | Firebase Auth, Firestore SDK, Analytics SDK | Authenticate users, write/read real-time data, log screen and feature events |
| **Storage** | Cloud Firestore | NoSQL document database | Persist user profiles, parking configuration, spot states, and vehicle records |
| **Real-time Delivery** | Firestore Listeners | `addSnapshotListener` (Android), Firestore observers (iOS) | Push occupancy updates to all connected clients within milliseconds |
| **Batch Analysis** | Firestore Queries | Aggregation queries on `parkingSpots`, `vehicleRecords` | Compute historical occupancy patterns, peak hours, and turnover rates for BQ-4 |
| **Visualization** | Manager Reports View | SwiftUI Charts (iOS), Compose components (Android) | Present occupancy trends, entry/exit counts, and peak-hour heatmaps to managers |
| **BQ Resolution** | Business Questions Engine | Server-side Firestore functions + client queries | Answer Type 2 questions by combining real-time state with historical aggregations |

**Rationale:** Firebase was selected as the unified analytics platform because it provides authentication, real-time database, event logging, and crash reporting under a single SDK. This minimizes integration complexity for a two-platform project (iOS + Android) and ensures consistent data schemas across both clients. The real-time listener pattern (rather than polling) directly supports BQ-13 (accuracy of displayed counts) by guaranteeing sub-second propagation of state changes.

---

## 3. Architectural Design (AD)

### 3.1 High-Level Architecture

```mermaid
C4Context
    title SD Smart Parking — System Context Diagram

    Person(driver, "Driver (Usuario)", "University student or professor who needs parking")
    Person(manager, "Manager (Gerente)", "Parking administrator who manages spots and reviews reports")

    System(mobileApps, "SD Smart Parking", "Native mobile applications for iOS and Android")

    System_Ext(firebase, "Firebase Platform", "Authentication, Firestore, Analytics, Crashlytics")
    System_Ext(maps, "Maps Services", "Google Maps SDK, Apple MapKit, Google Directions API")
    System_Ext(google, "Google Identity", "Google Sign-In OAuth 2.0 provider")

    Rel(driver, mobileApps, "Views availability, navigates, scans QR, manages profile")
    Rel(manager, mobileApps, "Creates records, views reports, configures parking")
    Rel(mobileApps, firebase, "Authenticates, reads/writes data, logs events", "HTTPS / gRPC")
    Rel(mobileApps, maps, "Calculates routes, displays maps", "HTTPS")
    Rel(mobileApps, google, "OAuth sign-in", "HTTPS")
```

**Rationale:** The system follows a **serverless architecture** with Firebase as the backend-as-a-service (BaaS). This eliminates the need for a custom server, reducing operational overhead and enabling the team to focus on mobile client features. The two external service integrations (Maps and Google Identity) are decoupled from the core data layer, making them replaceable without affecting the Firestore data model.

---

### 3.2 Design Patterns

```mermaid
flowchart LR
    subgraph Patterns["Design Patterns Applied"]
        MVVM["MVVM\n(Model-View-ViewModel)"]
        Observer["Observer Pattern\n(Reactive Data Binding)"]
        Repository["Repository Pattern\n(Data Abstraction)"]
        Strategy["Strategy Pattern\n(Auth Providers)"]
        Coordinator["Coordinator / NavGraph\n(Navigation)"]
    end

    MVVM -->|"Separates UI from logic"| A1["Views are stateless\nViewModels own business logic\nModels are plain data"]
    Observer -->|"Real-time updates"| A2["Firestore snapshot listeners\n@Published / StateFlow\nUI recomposes on data change"]
    Repository -->|"Abstracts data source"| A3["ParkingRepository hides Firestore\nViewModels don't know the DB\nEasy to swap to REST API"]
    Strategy -->|"Multiple auth methods"| A4["Email/Password\nGoogle Sign-In\nFace ID / Touch ID"]
    Coordinator -->|"Manages screen flow"| A5["NavGraph (Android)\nContentView routing (iOS)\nRole-based tab selection"]
```

| Pattern | Where Applied | Rationale |
|---------|--------------|-----------|
| **MVVM** | Both platforms | Cleanly separates UI (SwiftUI Views / Compose Screens) from business logic (ViewModels). Enables testability and parallel development. On iOS: `AuthViewModel`, `ParkingViewModel`. On Android: `NavigationViewModel`. |
| **Observer** | Data binding layer | `@Published` properties in Swift and `StateFlow` in Kotlin trigger automatic UI recomposition when data changes. Firestore `addSnapshotListener` pushes real-time updates without polling. This is essential for BQ-13 (real-time accuracy). |
| **Repository** | Data access layer (Android) | `ParkingRepository` encapsulates all Firestore operations. ViewModels depend on the repository interface, not on Firestore directly. This enables unit testing with mock repositories and future migration to a custom REST backend. |
| **Strategy** | Authentication | `AuthViewModel` supports three authentication strategies (email/password, Google OAuth, biometrics) behind a unified interface. The login screen presents all options; the ViewModel dispatches to the correct provider. This allows adding new providers (e.g., Apple Sign-In) without modifying the view layer. |
| **Coordinator** | Navigation | Android uses Jetpack Navigation with a `NavGraph` and nested graphs (`AUTH_GRAPH`, `MAIN_GRAPH`). iOS uses `ContentView` with role-based routing to `GerenteTabView` or `UsuarioTabView`. Both approaches centralize navigation logic and prevent deep coupling between screens. |

---

### 3.3 Mobile Layer Architecture (MVVM)

```mermaid
flowchart TB
    subgraph View["View Layer"]
        direction TB
        V1["LoginView / LoginScreen"]
        V2["DashboardView / HomeScreen"]
        V3["SpotsView / DetailsScreen"]
        V4["ActiveNavigationView / NavigationScreen"]
        V5["ProfileView / ProfileScreen"]
        V6["QRScannerView"]
        V7["ReportsView"]
        V8["BiometricLockView"]
    end

    subgraph ViewModel["ViewModel Layer"]
        VM1["AuthViewModel\n• signIn(email, password)\n• signInWithGoogle()\n• signInWithBiometrics()\n• register()\n• signOut()"]
        VM2["ParkingViewModel\n• fetchSpots()\n• updateSpotStatus()\n• fetchConfig()\n• createRecord()"]
        VM3["NavigationViewModel\n• onSensorChanged()\n• updateLocationAndBearing()\n• calculateDistance()\n• calculateBearing()"]
    end

    subgraph Model["Model Layer"]
        M1["User\n{id, name, email, role, cars[]}"]
        M2["ParkingSpot\n{id, floor, number, isOccupied}"]
        M3["ParkingConfig\n{floors, spotsPerFloor, rates}"]
        M4["VehicleRecord\n{plate, entry, exit, spotId, confidence}"]
        M5["Car\n{id, plate, name, userId}"]
        M6["NavigationState\n{bearing, location, distance}"]
    end

    subgraph DataSource["Data Source Layer"]
        DS1["Firebase Auth"]
        DS2["Cloud Firestore"]
        DS3["Device Sensors\n(GPS, Camera, Compass, Biometric)"]
        DS4["Maps SDK\n(Google Maps, Apple MapKit)"]
    end

    V1 & V5 & V8 --> VM1
    V2 & V3 & V7 --> VM2
    V4 & V6 --> VM3

    VM1 --> M1 & M5
    VM2 --> M2 & M3 & M4
    VM3 --> M6

    VM1 --> DS1 & DS2
    VM2 --> DS2
    VM3 --> DS3 & DS4

    style View fill:#E3F2FD,stroke:#1565C0
    style ViewModel fill:#FFF3E0,stroke:#E65100
    style Model fill:#E8F5E9,stroke:#2E7D32
    style DataSource fill:#FCE4EC,stroke:#C62828
```

**Rationale:** MVVM was chosen because both SwiftUI and Jetpack Compose are declarative UI frameworks that naturally bind to observable state objects. The ViewModel layer owns all business logic, side effects (network calls, sensor subscriptions), and state management. Views simply declare how to render a given state. This pattern is the industry standard for both Apple (recommended by Apple's SwiftUI documentation) and Android (recommended by Google's Architecture Guide) ecosystems, ensuring that any developer joining the team will recognize the structure immediately.

---

### 3.4 Backend & Data Architecture

```mermaid
erDiagram
    USERS {
        string uid PK
        string name
        string email
        string role "driver | manager"
        timestamp createdAt
    }
    CARS {
        string plate PK
        string name
        string userId FK
    }
    PARKING_CONFIG {
        int floors
        int spotsPerFloor
        float hourlyRate
        float dailyCap
        string buildingName
    }
    PARKING_SPOTS {
        string id PK
        int floor
        int number
        boolean isOccupied
        timestamp lastUpdated
    }
    VEHICLE_RECORDS {
        string id PK
        string plate
        timestamp entry
        timestamp exit
        string spotId FK
        float ocrConfidence
        string recordedBy FK
    }

    USERS ||--o{ CARS : "owns"
    USERS ||--o{ VEHICLE_RECORDS : "records (manager)"
    PARKING_SPOTS ||--o{ VEHICLE_RECORDS : "assigned to"
    PARKING_CONFIG ||--o{ PARKING_SPOTS : "defines capacity"
```

**Rationale:** The Firestore document model uses four top-level collections (`users`, `config`, `parkingSpots`, `vehicleRecords`). This flat structure (avoiding deep nesting) follows Firestore best practices for query performance and real-time listener efficiency. The `parkingSpots` collection uses `addSnapshotListener` for sub-second propagation of state changes to all connected clients. The `vehicleRecords` collection provides the historical data needed for Type 2 business questions (BQ-3, BQ-4) through time-range queries.

---

### 3.5 Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant Auth as Firebase Auth
    participant Firestore as Cloud Firestore
    participant Biometric as Face ID / Touch ID
    participant Google as Google Sign-In

    alt Email/Password Login
        User->>App: Enter email + password
        App->>Auth: signIn(email, password)
        Auth-->>App: FirebaseUser (uid)
    else Google Sign-In
        User->>App: Tap "Sign in with Google"
        App->>Google: GIDSignIn.signIn()
        Google-->>App: idToken + accessToken
        App->>Auth: signIn(GoogleCredential)
        Auth-->>App: FirebaseUser (uid)
    else Biometric Login (iOS)
        User->>App: Tap Face ID / Touch ID
        App->>Biometric: evaluatePolicy(.biometrics)
        Biometric-->>App: success
        App->>Auth: getCurrentUser()
        Auth-->>App: cached FirebaseUser (uid)
    end

    App->>Firestore: getDocument("users/{uid}")
    alt User exists
        Firestore-->>App: User document {name, email, role, cars[]}
    else New user
        App->>Firestore: setData("users/{uid}", {name, email, role: "driver"})
        Firestore-->>App: Created
    end

    App->>App: Route based on role
    alt role == "manager"
        App->>User: Show GerenteTabView / Manager Dashboard
    else role == "driver"
        App->>User: Show UsuarioTabView / Driver Dashboard
    end
```

**Rationale:** Three authentication strategies are supported to cover different user preferences and security requirements. Email/password provides a universal fallback. Google Sign-In reduces friction for users with existing Google accounts (common in university settings). Face ID/Touch ID enables rapid re-authentication after the initial login, improving UX for frequent users. The biometric flow reuses the cached Firebase session rather than re-authenticating against the server, providing instant access while maintaining security through the OS-level biometric check.

---

### 3.6 Architectural Tactics

| Quality Attribute | Tactic | Implementation | Rationale |
|-------------------|--------|----------------|-----------|
| **Performance** | Throttled route recalculation | `NavigationManager` only recalculates when user moves >50m from last calculation point | Prevents excessive API calls to Maps services and reduces battery drain during active navigation. |
| **Performance** | Sensor reading filtering | `NavigationManager` ignores GPS readings with `horizontalAccuracy > 50m` or timestamps older than 10s | Ensures only high-quality location data drives UI updates, preventing visual jitter from inaccurate fixes. |
| **Availability** | Real-time listeners over polling | Firestore `addSnapshotListener` (Android) and Firestore observers (iOS) | Guarantees immediate state propagation without periodic polling overhead. If the connection drops, Firestore SDK automatically reconnects and re-syncs. |
| **Security** | Multi-factor authentication | Firebase Auth + biometric verification via `LocalAuthentication` (iOS) | Combines server-side credential validation with device-level biometric gating. Even if a session token is compromised, biometric re-lock prevents unauthorized access. |
| **Modifiability** | Repository pattern | `ParkingRepository` (Android) abstracts all Firestore operations behind a clean interface | ViewModels depend on repository methods, not Firestore APIs. Migrating to a custom REST backend requires changing only the repository implementation. |
| **Modifiability** | Role-based view routing | `ContentView` (iOS) and `NavGraph` (Android) route to different tab structures based on `user.role` | Adding a new role (e.g., "security") only requires adding a new tab view and a routing case — no changes to existing views. |
| **Usability** | Context-aware navigation | GPS location + compass bearing + ETA calculation adapt the UI based on user's physical context | The navigation view changes its display (distance, bearing arrow, ETA) as the user moves. This directly supports BQ-6 (distance-based alerts). |
| **Testability** | Debug mock login | `#if DEBUG` blocks in `AuthViewModel` provide mock user/manager logins | Developers can test role-specific flows without setting up Firebase accounts, accelerating development iteration. |

---

## 4. Implemented Features (IF)

### 4.1 Feature Inventory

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

---

### 4.2 Viva Voce Feature Mapping

The following table maps each required feature category to the specific implementations on each platform, with justification.

#### a) Functionality that uses at least one phone sensor

| Platform | Feature | Sensor(s) Used | Justification |
|----------|---------|----------------|---------------|
| **iOS** | QR Code Spot Scanner | **Camera** (AVFoundation `AVCaptureDevice`) | The `QRScannerView` wraps `AVCaptureSession` with `AVCaptureMetadataOutput` configured for `.qr` metadata type. The camera sensor captures video frames, the metadata output detects and decodes QR codes in real-time. This is used to confirm parking spot reservations by scanning a physical QR code at the spot. |
| **iOS** | Active Navigation | **GPS** (CoreLocation `CLLocationManager`) | `NavigationManager` uses `CLLocationManager.startUpdatingLocation()` to continuously track user position. GPS readings are filtered for accuracy (<50m horizontal) and freshness (<10s). The location data drives ETA calculation and route rendering. |
| **Android** | Compass Navigation | **Magnetometer** + **Accelerometer** (SensorManager) | `NavigationViewModel` registers listeners for `TYPE_ACCELEROMETER` and `TYPE_MAGNETIC_FIELD` sensors. It computes the rotation matrix and extracts the azimuth (bearing) to render an animated compass arrow pointing toward the SD building. |
| **Android** | Location Tracking | **GPS** (FusedLocationProviderClient) | `LocationManager` obtains real-time GPS coordinates. `NavigationViewModel` calculates bearing and distance to the destination using trigonometric formulas. |

#### b) Functionality that answers Type 2 questions

| Platform | Feature | Business Question Answered | Justification |
|----------|---------|---------------------------|---------------|
| **Both** | Real-time Parking Availability Dashboard | **BQ-3**: "What is the probability a user will find parking within 10 minutes?" | The home screen / dashboard displays the current count of available vs. occupied spots per floor, fetched from Firestore in real-time. By viewing current availability before departing, users can assess their probability of finding a spot. The system answers this question directly: if availability is >0 and the user's ETA is <10 minutes, the probability is high. |
| **Both** | Context-aware Navigation with ETA | **BQ-5**: "When should desist recommendations trigger for queue times >15 min?" | The navigation feature computes real-time ETA from the user's current GPS position to the SD building. When combined with current occupancy data (0 spots available + high ETA), the app can determine when to display a "parking full — consider alternatives" notification. |

#### c) Functionality that is context-aware

| Platform | Feature | Context Used | Justification |
|----------|---------|-------------|---------------|
| **iOS** | Active Navigation View | **Physical location** (GPS coordinates) + **Movement** (route recalculation on >50m movement) | `NavigationManager` adapts its display based on the user's real-time location. ETA, distance, and route update as the user moves. The map re-centers on the user's position. The 50m movement threshold is a context-aware optimization that reduces unnecessary recalculations when the user is stationary. |
| **Android** | Compass + Distance Navigation | **Physical location** (GPS) + **Device orientation** (magnetometer bearing) + **Spatial relationship** (bearing-to-destination) | `NavigationViewModel` combines the user's GPS location with device orientation to render a compass arrow that physically points toward the SD building. The bearing, distance, and compass all update based on the user's real-world context — their position and the direction they are facing. |
| **iOS** | Biometric Lock Screen | **Device capabilities** (Face ID vs. Touch ID vs. none) | `BiometricLockView` detects which biometric sensor is available on the device (`LAContext.biometryType`) and adapts the UI accordingly — showing a Face ID icon on iPhone X+, a Touch ID icon on older devices, or a generic lock icon when no biometric hardware is present. |

#### d) Functionality that is considered a smart feature

| Platform | Feature | Smart Aspect | Justification |
|----------|---------|-------------|---------------|
| **iOS** | Manager Vehicle Record with OCR Confidence | **Automated data quality scoring** | When a manager creates a vehicle entry record, the system captures OCR confidence scores for license plate recognition. This smart feature enables the system to flag low-confidence readings for manual review, improving data quality over time. |
| **Both** | Predictive ETA Navigation | **Route optimization** | The navigation system doesn't just calculate straight-line distance — it uses the Maps APIs (MapKit / Google Maps) to compute actual driving routes with real-time traffic data, providing an intelligent ETA that accounts for road conditions. This directly supports BQ-5 (desist threshold) by providing accurate arrival time predictions. |
| **iOS** | Throttled Route Recalculation | **Intelligent resource management** | `NavigationManager` applies a 50m movement threshold before recalculating routes, and filters GPS readings for accuracy (<50m) and freshness (<10s). This smart behavior optimizes battery life and API usage without degrading the user experience. |

#### e) Functionality that allows user authentication

| Platform | Feature | Auth Method | Justification |
|----------|---------|-------------|---------------|
| **iOS** | Multi-method Authentication | **Email/Password** + **Google Sign-In** + **Face ID/Touch ID** | `AuthViewModel` implements three authentication strategies. Email/password uses `Auth.auth().signIn()`. Google uses `GIDSignIn.sharedInstance.signIn()` with Firebase credential exchange. Biometrics use `LAContext.evaluatePolicy(.deviceOwnerAuthenticationWithBiometrics)` to re-authenticate against a cached Firebase session. User registration creates a Firestore document with role assignment. |
| **Android** | Firebase Authentication | **Email/Password** | `LoginScreen` and `RegisterScreen` implement Firebase Auth with form validation, loading states, and error handling. Registration includes expanded fields (phone, vehicle details, user role). Session state is managed by Firebase Auth's built-in persistence. |
| **Both** | Role-based Access Control | **Firestore role field** | After authentication, the app reads `users/{uid}.role` from Firestore. The value (`"driver"` or `"manager"`) determines which tab view / navigation graph is presented. This ensures managers and drivers see completely different feature sets. |

#### f) Functionality that uses external services (non-authentication)

| Platform | Feature | External Service | Justification |
|----------|---------|-----------------|---------------|
| **Both** | Firebase Firestore Real-time Database | **Google Cloud Firestore** | `ParkingRepository` (Android) and `ParkingViewModel` (iOS) perform CRUD operations against Firestore collections (`users`, `parkingSpots`, `config`, `vehicleRecords`). Snapshot listeners provide real-time data synchronization across all connected clients. This is the primary external service powering the app's core functionality. |
| **iOS** | Google Maps Navigation | **Google Maps SDK for iOS** | `GoogleMapsView` opens the Google Maps app with a pre-configured route to the SD building. `NavigationManager` uses `MKDirections` (Apple Maps API) to calculate routes, ETA, and distance. |
| **Android** | Google Maps Navigation | **Google Maps (Intent-based)** | `MapsHelper` launches Google Maps via intent with destination coordinates pre-filled. Users get turn-by-turn navigation powered by Google's routing engine. |
| **iOS** | Google Sign-In | **Google Identity Services** | `GIDSignIn.sharedInstance.signIn(withPresenting:)` opens Google's OAuth consent screen. The returned `idToken` is exchanged for a Firebase credential, linking the Google identity to the app's user system. |




[iOS Team ViVAVOCE Support ](https://github.com/Aplicaciones-Moviles-SEC-1-G2/Wiki/wiki/Viva-Vocw-2-Support)
