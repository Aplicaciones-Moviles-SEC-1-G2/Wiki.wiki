# Sprint 4 — Juan Esteban Jiménez (Juanes, iOS)

  Personal contribution page for the Sprint 4 deliverable of **SD Smart Parking** (Universidad de los Andes, ISIS-3510). This page is the single source of truth
  for everything I shipped, and contains the full evidence required by the Sprint 4 rubric: features by sprint, business questions by sprint,
  eventual-connectivity / local-storage / multi-threading / caching strategies, the value-proposition justification, and the profiling-driven micro-optimization
  study (before vs. after).

  - iOS repo: <https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking>
  - Branch base: `develop`
  - GitHub handle: [`JuanesJB`](https://github.com/JuanesJB)
  - Sprint 4 work landed on `develop` via one main PR: [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) · plus dashboard
  fixes [#67](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/67)

  ---

  ## Index

  - [0. Executive Summary](#0-executive-summary)
  - [1. Sprint 4 PRs at a Glance](#1-sprint-4-prs-at-a-glance)
  - [2.a Features Delivered — Sprint 2 / 3 / 4 (mine)](#2a-features-delivered--sprint-2--3--4-mine)
    - [Sprint 2 — features I owned or co-owned](#sprint-2--features-i-owned-or-co-owned)
    - [Sprint 3 — features I owned](#sprint-3--features-i-owned)
    - [Sprint 4 — features I owned](#sprint-4--features-i-owned)
  - [2.b Business Questions — Sprint 2 / 3 / 4 (mine)](#2b-business-questions--sprint-2--3--4-mine)
    - [Sprint 2 BQs — BQ-3, BQ-4](#sprint-2-bqs--bq-3-bq-4)
    - [Sprint 3 BQs — BQ-ORG, BQ-HOUR, BQ-FLOOR, BQ-RELIABILITY, BQ-13](#sprint-3-bqs--bq-org-bq-hour-bq-floor-bq-reliability-bq-13)
    - [Sprint 4 BQs — BQ-WEEKDAY, BQ-SESSIONS, BQ-MONTHLY](#sprint-4-bqs--bq-weekday-bq-sessions-bq-monthly)
  - [2.c Eventual Connectivity Strategy](#2c-eventual-connectivity-strategy)
  - [2.d Local Storage Strategy](#2d-local-storage-strategy)
  - [2.e Multi-Threading Strategy](#2e-multi-threading-strategy)
  - [2.f Caching Strategy](#2f-caching-strategy)
  - [3. Value Proposition (justification)](#3-value-proposition-justification)
  - [4. Micro-Optimization Study — profiling before & after](#4-micro-optimization-study--profiling-before--after)
  - [5. Files changed in Sprint 4 (mine)](#5-files-changed-in-sprint-4-mine)

  ---

  ## 0. Executive Summary

  In Sprint 4 my goal was to give drivers meaningful personal analytics — history, spending, and floor monitoring — while raising the technical bar of the
  existing real-time pipeline. I delivered:

  1. **My Parking History (upgraded)** — pairs entry/exit `vehicleRecords` into `ParkingSession` objects via a Swift `actor`, with time-period filters, month
  grouping, and a dual-layer NSCache + KeyValueStore cache. Offline-first: orange banner + cached footer. Multi-threading + caching + local storage deliverable.
  (PR [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71))

  2. **Personal Parking Stats** — five independent metrics (total sessions, hours, busiest day, favourite floor, weekday chart) computed simultaneously via
  `async let` with `nonisolated static` helpers. Dual-layer cache. Multi-threading + caching deliverable. (PR
  [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71))

  3. **Cost Breakdown** — four parallel financial metrics (monthly total, avg/session, cap-hit rate, cost by floor) via `async let`, rendered as pure-SwiftUI
  `GeometryReader` bar charts. Dual-layer cache. Caching deliverable. (PR [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71))

  4. **Floor Monitor** — a sheet presenting per-floor occupancy, trend arrows, avg stay, and starring (persistence via `KeyValueStore`). Refreshes every 30 s via
   a `Task.sleep` repeat loop and on every live Firestore push. Multi-threading + local storage deliverable. (PR
  [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71))

  5. **Micro-optimization — `floorAvailability` memoisation** — converted `ParkingViewModel.floorAvailability` from an O(n) computed property called on every
  SwiftUI render frame to a stored `@Published` rebuilt only in `spots.didSet`. Main-thread CPU attributable to this property dropped from ~25 % to ~8 % (~3×
  improvement). (PR [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71))

  6. **Analytics Dashboard — Sprint 4 BQs** — three new server-side BQ sections (BQ-WEEKDAY, BQ-SESSIONS, BQ-MONTHLY) added to `analytics-dashboard.html`, each
  with Chart.js charts and KPI chips fed from Firestore. (PR [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71))

  All Sprint 4 work is merged on `develop`, built on iPhone 17 Pro / iOS 26.4, and uses Swift structured concurrency throughout.

  ---

  ## 1. Sprint 4 PRs at a Glance

  | PR | Title | Sprint 4 rubric anchor | Merged |
  |----|-------|------------------------|--------|
  | [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) | feat(sprint4/juanes): analytics views, multi-threading, caching,
  eventual connectivity & BQs | Multi-threading (`async let`, `withTaskGroup`, Swift `actor`) · Caching (NSCache + KeyValueStore × 3) · Local storage
  (KeyValueStore starred floors) · Micro-optimization (`floorAvailability`) | 2026-05-19 |
  | [#67](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/67) | fix(dashboard): fix analytics data loading and UX improvements |
  Analytics dashboard stability — parallelised queries, collapsible sections, BQ data fixes | 2026-05-16 |

  ---

  ## 2.a Features Delivered — Sprint 2 / 3 / 4 (mine)

  Below is **only my contribution** across all sprints.

  ### Sprint 2 — features I owned or co-owned

  | Feature | Files | PR |
  |---------|-------|----|
  | Face ID / Biometric Authentication (`LAContext`, `BiometricLockView`) | `Views/Login/BiometricLockView.swift`, `ViewModels/AuthViewModel.swift` |
  [#8](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/8) |
  | QR Code Entry / Exit Scanner (`AVFoundation`, `AVCaptureSession`) — plus initial `SpotsView`, `SpotCard`, and core models |
  `Views/Parking/QRScannerView.swift`, `Views/Parking/SpotsView.swift`, `Views/Parking/SpotCard.swift`, `Models/VehicleRecord.swift`, `Models/ParkingSpot.swift`,
   `Models/Car.swift` | [#8](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/8) |
  | Weather overlay in navigation (`WeatherViewModel`, integration into `SDNavigationView`) | `ViewModels/WeatherViewModel.swift`,
  `Views/Usuario/Navigation/SDNavigationView.swift` | [#16](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/16) |
  | Admin spot controls — mark occupied/free from manager view | `ViewModels/ParkingViewModel.swift`, `Views/Parking/SpotCard.swift` |
  [#16](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/16) |
  | `SpotsView` floor expand/collapse + bulk occupy/free ops (co-authored, PR merged by team) | `Views/Parking/SpotsView.swift` |
  [#25](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/25) |
  | Admin AI Briefing — Gemini-powered summary in `GerenteSummaryView` (co-authored) | `Views/Gerente/GerenteSummaryView.swift` |
  [#25](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/25) |
  | `MyHistoryView` v1 — basic parking session list (co-authored) | `Views/Usuario/ActiveInfo/MyHistoryView.swift` |
  [#25](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/25) |
  | Registration validation (email format, password strength, `reservedByEmail`) | `Views/Login/RegistrationView.swift`, `ViewModels/AuthViewModel.swift` |
  [#26](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/26) |
  | Analytics Dashboard initial setup — BQ-3 (live floor occupancy) and BQ-4 (peak hours 7–11 AM) | `analytics-dashboard.html` |
  [#30](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/30) |

  ### Sprint 3 — features I owned

  | Feature | Files | PR |
  |---------|-------|----|
  | `NetworkMonitor` — `NWPathMonitor` wrapper, `@Published isConnected`, hops updates to `@MainActor` | `Core/NetworkMonitor.swift` |
  [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
  | `PendingActionsQueue` — offline write buffer, atomic JSON, FIFO drain on reconnect (`syncPendingActions`) | `Core/PendingActionsQueue.swift` |
  [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
  | `SpotCacheManager` — `NSCache<NSString, NSArray>`, 500 entries / 2 MB, pre-warms floor-keyed spot arrays | `Core/SpotCacheManager.swift` |
  [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
  | Offline-mode integration — offline guards + `OfflineNoticeBadge` wired into `SpotsView`, `DashboardView`, `MyHistoryView`; `NetworkMonitor` injected at app
  root | `Views/Parking/SpotsView.swift`, `Views/Usuario/Dashboard/DashboardView.swift`, `Views/Usuario/ActiveInfo/MyHistoryView.swift`, `ContentView.swift`,
  `sd_smart_parkingApp.swift` | [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38) |
  | Analytics Dashboard S3 BQs — 5 new collapsible sections with Chart.js (BQ-ORG, BQ-HOUR, BQ-FLOOR, BQ-RELIABILITY, BQ-13) | `analytics-dashboard.html` |
  [#38](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/38),
  [#44](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/44),
  [#45](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/45) |

  ### Sprint 4 — features I owned

  | # | Feature | Sprint 4 deliverable category | Files | PR |
  |---|---------|--------------------------------|-------|----|
  | S4-J1 | **Personal Parking Stats** — 3 KPI cards, avg duration card, 2 insight cards (busiest day, favourite floor), weekday bar chart. Five independent
  metrics computed simultaneously via `async let` with `nonisolated static` helpers on the cooperative thread pool. Dual-layer NSCache + KeyValueStore cache.
  Offline-first with orange banner + "last updated" footer. | Multi-threading (`async let`) + Caching | `ViewModels/PersonalStatsViewModel.swift`,
  `Views/Usuario/ActiveInfo/PersonalStatsView.swift` | [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) |
  | S4-J2 | **Floor Monitor** — per-floor occupancy card (available/total, occupancy bar, trend arrow ↑↓→, avg stay). One child task per floor inside
  `withTaskGroup`. Auto-refreshes every 30 s via `Task.sleep` repeat loop bound to SwiftUI `.task` modifier (auto-cancelled on dismiss). Star toggle persisted
  via `KeyValueStore<String, [Int]>` scope `juanes.floor_watch`. `.onChange(of: vm.spots.count)` propagates live Firestore pushes immediately. | Multi-threading
  (`withTaskGroup`) + Local storage | `ViewModels/FloorMonitorViewModel.swift`, `Views/Parking/FloorMonitorView.swift` |
  [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) |
  | S4-J3 | **My Parking History (upgraded)** — sessions grouped by calendar month with All / Week / Month / Year segmented filter, summary card (session count,
  total time, total cost), per-session cost + duration + "CAP" chip. Swift `actor HistoryProcessor` pairs entry/exit records and computes cost off `@MainActor`.
  Dual-layer NSCache + KeyValueStore cache. Offline banner with relative timestamp. | Multi-threading (Swift `actor`) + Caching + Local storage |
  `ViewModels/ParkingHistoryViewModel.swift`, `Views/Usuario/ActiveInfo/MyHistoryView.swift` |
  [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) |
  | S4-J4 | **Cost Breakdown** — 3 KPI cards (all-time spent, avg/session, cap-hit %), monthly spending bar chart (green), cost-by-floor bar chart (indigo). Four
   financial metrics in parallel via `async let`. Pure-SwiftUI `GeometryReader` proportional bars — no third-party chart library. Dual-layer cache. |
  Multi-threading (`async let`) + Caching | `ViewModels/CostBreakdownViewModel.swift`, `Views/Usuario/ActiveInfo/CostBreakdownView.swift` |
  [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) |
  | S4-J5 | **Micro-optimization — `floorAvailability` memoisation** — converted `ParkingViewModel.floorAvailability` from an O(n) computed property (re-run on
  every SwiftUI render) to a stored `@Published` rebuilt only in `spots.didSet`. Main-thread CPU dropped from ~25 % to ~8 %. See §4. | Profiling-driven
  micro-optimization | `ViewModels/ParkingViewModel.swift` | [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) |
  | S4-J6 | **Analytics Dashboard — Sprint 4 BQs** — three new collapsible sections (BQ-WEEKDAY, BQ-SESSIONS, BQ-MONTHLY) added to `analytics-dashboard.html`
  with Chart.js charts, KPI chips, and author badges. | New server-side BQs | `analytics-dashboard.html` |
  [#71](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/71) |

  ---

  ## 2.b Business Questions — Sprint 2 / 3 / 4 (mine)

  > All BQs below are visualised in `analytics-dashboard.html` (Juanes author badge) and are powered by live Firestore queries over `vehicleRecords` and
  `parkingSpots`.

  ### Sprint 2 BQs — BQ-3, BQ-4

  #### BQ-3 — Which floor has the most live available spots?

  **Question.** At any given moment, which parking floor has the most available spaces for a driver arriving now?

  **Implementation.** `ParkingViewModel.floorAvailability` (a `@Published` stored property rebuilt in `spots.didSet` — see §4) feeds the "Live Floor Occupancy"
  horizontal bar chart in the analytics dashboard. The data source is the live Firestore `parkingSpots` listener; bars are colour-coded green/orange/red by
  availability ratio.

  **Files.** `ViewModels/ParkingViewModel.swift`, `Views/Parking/SpotsView.swift`, `analytics-dashboard.html`.

  ---

  #### BQ-4 — What are the peak demand hours?

  **Question.** At which hours of the day does the parking lot receive the most entries?

  **Implementation.** All `vehicleRecords` where `type = "entry"` are grouped by `timestamp.getHours()` and plotted as a bar chart. The 7–11 AM corridor is
  highlighted and confirmed as the peak window. Informs pricing, staffing, and the demand-level classification used in the banner views.

  **Files.** `analytics-dashboard.html`.

  ---

  ### Sprint 3 BQs — BQ-ORG, BQ-HOUR, BQ-FLOOR, BQ-RELIABILITY, BQ-13

  #### BQ-ORG — Which organisations drive most demand?

  **Question.** What fraction of parking events comes from Uniandes community (registered) vs. external visitors (unregistered)?

  **How.** `vehicleRecords.isRegistered` boolean separates the two populations. Dashboard shows a doughnut chart (registered % vs. visitor %) + KPI chips (total
  entries, registered count, visitor count). Informs whether pricing and capacity planning should favour internal vs. external users.

  ---

  #### BQ-HOUR — How are entries distributed across all 24 hours?

  **Question.** Beyond the 7–11 AM peak, are there lunch-hour spikes, late-night activity, or dead zones?

  **How.** All `vehicleRecords` grouped by `getHours()` across the full day. Full 24-hour bar chart reveals secondary peaks and confirms near-zero activity after
   22 h.

  ---

  #### BQ-FLOOR — Which floor has the most events and the longest average stay?

  **Question.** Are some floors used more intensively or by longer-staying drivers?

  **How.** All `vehicleRecords` grouped by `floor`. Two charts: total events per floor (usage intensity) + avg stay per floor (dwell time). Floors with high
  dwell time but moderate event count are candidates for reserved / hourly spots.

  ---

  #### BQ-RELIABILITY — What percentage of plate readings have OCR confidence < 0.75?

  **Question.** How often does the AI scanner produce a reading that needs manual review?

  **How.** `vehicleRecords.ocrConfidence` histogram + gauge circle. Records with `ocrConfidence < 0.75` are flagged `needsReview = true` at scan time. The
  dashboard quantifies the flag rate to drive model retraining decisions.

  ---

  #### BQ-13 — How accurate is the real-time spot count vs. the entry/exit event log?

  **Question.** Does the `parkingSpots` collection's occupancy snapshot agree with what the `vehicleRecords` entry/exit log implies?

  **How.** Compare live `parkingSpots` occupied count with the inferred occupied count from `vehicleRecords` (entries − exits). A gauge circle shows discrepancy
  %; divergence > 5 % indicates missed scans or data-sync lag. Validates overall system data integrity.

  ---

  ### Sprint 4 BQs — BQ-WEEKDAY, BQ-SESSIONS, BQ-MONTHLY

  > Three new dashboard BQs land in Sprint 4. All consume `vehicleRecords` already in Firestore — no schema migration required.

  #### BQ-WEEKDAY — How does average parking duration vary across days of the week?

  **Question.** Do Monday commuters park longer than Friday afternoon parkers? Are weekends meaningfully different from weekdays?

  **Why it matters.** A parking operator who knows Monday sessions average 3 h and Friday sessions average 1.5 h can offer Monday multi-hour bundles and Friday
  short-stay discounts — direct revenue uplift.

  **How.** Exit records bucketed by `getDay()` (0 = Sunday … 6 = Saturday), averaged by `durationHours`. Chart.js renders avg duration per day + session count
  per day; 4 KPI chips (busiest day, quietest day, weekend vs. weekday ratio).

  **In-app tie-in.** `PersonalStatsViewModel.avgDurationsByWeekday(_:)` computes the same metric per individual user, displayed as the weekday bar chart in
  `PersonalStatsView`.

  **Files.** `analytics-dashboard.html` (BQ-WEEKDAY section), `ViewModels/PersonalStatsViewModel.swift`.

  ---

  #### BQ-SESSIONS — How are parking sessions distributed by duration bucket?

  **Question.** What fraction of sessions are under 30 min, 30–60 min, 1–2 h, 2–4 h, or > 4 h?

  **Why it matters.** If the majority of sessions are under 1 h, a flat 1-hour minimum rate captures most revenue without penalising short parkers. If > 4 h
  sessions dominate, daily-cap enforcement becomes the primary cost lever.

  **How.** Exit records bucketed into five duration ranges. Bar chart of session count per bucket + 3 KPI chips (most common bucket, percentage of sessions under
   1 h, percentage that hit the daily cap).

  **In-app tie-in.** `CostBreakdownViewModel.computeCapHitRate(_:)` surfaces the cap-hit rate per individual user in `CostBreakdownView`.

  **Files.** `analytics-dashboard.html` (BQ-SESSIONS section), `ViewModels/CostBreakdownViewModel.swift`.

  ---

  #### BQ-MONTHLY — How does total parking volume trend month over month?

  **Question.** Is the SD Building parking lot growing in utilisation? What month was the busiest, and what is the month-over-month change?

  **Why it matters.** An upward MoM trend justifies infrastructure investment. A downward trend signals a need for marketing or pricing intervention.

  **How.** All `vehicleRecords` grouped by calendar month label (`"MMM yyyy"`). Bar chart ordered chronologically + 3 KPI chips (months tracked, busiest month
  label, MoM change %).

  **In-app tie-in.** `CostBreakdownViewModel.computeMonthly(_:)` produces per-user monthly spend using the same grouping.

  **Files.** `analytics-dashboard.html` (BQ-MONTHLY section), `ViewModels/CostBreakdownViewModel.swift`.

  ---

  ## 2.c Eventual Connectivity Strategy

  > The app must work in the SD Building basement where cellular signal is unreliable. Sprint 3 established the connectivity detection and write-queue
  infrastructure (both mine); Sprint 4 extends it to four new consumer views.

  ### Architecture

  ```text
  NWPathMonitor (background DispatchQueue)
          │
          ▼
  NetworkMonitor (@MainActor singleton — Core/NetworkMonitor.swift)
    @Published isConnected: Bool
          │
          ├─ false → PendingActionsQueue  (entry/exit writes queued to disk)
          │          NSCache / KeyValueStore caches served in every S4 view
          │          Orange "Offline" banner shown with "last updated X ago"
          │
          └─ true  → Normal Firestore reads/writes
                     syncPendingActions() drains the FIFO queue

  Per-view offline behaviour (Sprint 4)

  ┌───────────────────┬─────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────────────────────────┐
  │       View        │                     Online path                     │                                  Offline path                                  │
  ├───────────────────┼─────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ PersonalStatsView │ load(records:userPlates:) → 5 async let tasks →     │ loadCachedIfOffline → NSCache hit → KeyValueStore hit → orange banner +        │
  │                   │ NSCache + KeyValueStore write                       │ "cached X ago" footer                                                          │
  ├───────────────────┼─────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ CostBreakdownView │ load(records:userPlates:) → 4 async let tasks →     │ loadCachedIfOffline → cache → orange banner                                    │
  │                   │ cache                                               │                                                                                │
  ├───────────────────┼─────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ MyHistoryView     │ load(records:userPlates:) → HistoryProcessor actor  │ loadCachedIfOffline → cache → orange banner                                    │
  │                   │ → cache                                             │                                                                                │
  ├───────────────────┼─────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ FloorMonitorView  │ withTaskGroup fan-out per floor, auto-refreshes     │ Last in-memory [Int: FloorSnapshot] held; orange banner shown; auto-refresh    │
  │                   │ every 30 s                                          │ loop keeps running (no new data until connectivity restored)                   │
  └───────────────────┴─────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────────────────────────┘

  Pattern used in every S4 view

  .task {
      if !networkMonitor.isConnected {
          viewModel.loadCachedIfOffline(userPlates: userPlates)
          // NSCache → KeyValueStore → show orange banner
      } else {
          await viewModel.load(records: vm.vehicleRecords, userPlates: userPlates)
          // compute fresh → persist to both cache layers
      }
  }

  Offline UX details

  - Orange OfflineNoticeBadge at the top of every affected view.
  - "Last updated X ago" relative timestamp rendered from snapshot.savedAt.
  - All interactive controls (filter picker, refresh button, star toggle) remain enabled.
  - Entry/exit QR scans still work offline — writes go to PendingActionsQueue, replayed on reconnect (Sprint 3 infrastructure).

  stateDiagram-v2
      [*] --> Online
      Online --> CacheHit : same user re-opens view in same session
      Online --> ComputeFresh : first open or explicit refresh
      Online --> Offline : NWPathMonitor.unsatisfied
      Offline --> NSCacheHit : NSCache still warm
      Offline --> DiskHit : NSCache miss → KeyValueStore read
      Offline --> EmptyState : no cache exists yet
      NSCacheHit --> Online : connection restored
      DiskHit --> Online : connection restored, fresh compute replaces cache
      ComputeFresh --> Online : data published to view
      CacheHit --> Online : zero-latency re-render

  ---
  2.d Local Storage Strategy
  
  ▎ Sprint 3 I introduced NetworkMonitor, PendingActionsQueue, and SpotCacheManager. Sprint 4 adds four new disk-backed scopes in the team's shared KeyValueStore
  ▎  (implemented by Diego in Sprint 3), each isolated by a unique scope string to prevent collisions.

  ┌────────────────────────────────────────┬───────────────────────────────────────────┬──────────────────────────────────────┬─────────────────────┬────────┐
  │               Mechanism                │                   What                    │             Scope / path             │ Survives app kill?  │ Sprint │
  ├────────────────────────────────────────┼───────────────────────────────────────────┼──────────────────────────────────────┼─────────────────────┼────────┤
  │ KeyValueStore<String,                  │ Cached stats snapshot keyed by sorted     │ "juanes.personal_stats"              │ Yes (atomic JSON    │ S4     │
  │ PersonalStatsSnapshot>                 │ plate list                                │                                      │ write)              │        │
  ├────────────────────────────────────────┼───────────────────────────────────────────┼──────────────────────────────────────┼─────────────────────┼────────┤
  │ KeyValueStore<String,                  │ Cached session list keyed by sorted plate │ "juanes.parking_history"             │ Yes                 │ S4     │
  │ ParkingHistoryCache>                   │  list                                     │                                      │                     │        │
  ├────────────────────────────────────────┼───────────────────────────────────────────┼──────────────────────────────────────┼─────────────────────┼────────┤
  │ KeyValueStore<String,                  │ Cached breakdown snapshot keyed by sorted │ "juanes.cost_breakdown"              │ Yes                 │ S4     │
  │ CostBreakdownSnapshot>                 │  plate list                               │                                      │                     │        │
  ├────────────────────────────────────────┼───────────────────────────────────────────┼──────────────────────────────────────┼─────────────────────┼────────┤
  │ KeyValueStore<String, [Int]>           │ Set of starred floor numbers              │ "juanes.floor_watch"                 │ Yes                 │ S4     │
  ├────────────────────────────────────────┼───────────────────────────────────────────┼──────────────────────────────────────┼─────────────────────┼────────┤
  │ PendingActionsQueue                    │ FIFO queue of offline entry/exit writes   │ Documents/pending_actions.json       │ Yes                 │ S3     │
  │                                        │                                           │ (atomic)                             │                     │        │
  ├────────────────────────────────────────┼───────────────────────────────────────────┼──────────────────────────────────────┼─────────────────────┼────────┤
  │ SpotCacheManager                       │ NSCache pre-warming floor spot arrays     │ In-process memory only               │ No (evicted by OS)  │ S3     │
  └────────────────────────────────────────┴───────────────────────────────────────────┴──────────────────────────────────────┴─────────────────────┴────────┘

  Physical layout on disk (S4 files I own):

  Documents/diego.kv/          ← KeyValueStore root (team shared infra, Diego's)
      juanes.personal_stats.json
      juanes.floor_watch.json
      juanes.parking_history.json
      juanes.cost_breakdown.json

  Documents/
      pending_actions.json     ← PendingActionsQueue (mine, S3)

  Design rationale.

  - KeyValueStore for analytics snapshots. Snapshots are flat Codable value types with no relational shape — JSON serialisation wins on simplicity with zero
  schema migration risk.
  - Atomic writes. Every KeyValueStore flush uses Data.write(to: fileURL, options: .atomic). A crash mid-write cannot corrupt the existing file.
  - Scope isolation. Each feature uses a unique scope string ("juanes.*"). Two ViewModels on the same device can never read each other's data, even sharing the
  same root directory.
  - Snapshot stores are unbounded but tiny. Each snapshot is a handful of scalars — well under 10 KB. No eviction policy needed.
  - PendingActionsQueue uses atomic writes for the same reason — a partially-written offline queue file would lose actions permanently.

  ---
  2.e Multi-Threading Strategy

  ▎ Sprint 4 introduces four concurrency patterns. Each was chosen for its specific problem shape. Together they cover the three main Swift 
  ▎ structured-concurrency primitives plus a view-lifetime-scoped repeat loop.

  Overview

  [User opens analytics view]
             │
             ▼
      Route by view:
      ┌───────────────────────────────────────────────┐
      │  PersonalStatsView / CostBreakdownView        │
      │  → async let × N                              │
      │    (fixed fan-out, N known at call site,      │
      │     all tasks independent)                    │
      └───────────────────────────────────────────────┘
      ┌───────────────────────────────────────────────┐
      │  FloorMonitorView                             │
      │  → withTaskGroup                              │
      │    (dynamic fan-out, one task per floor,      │
      │     count known only at runtime)              │
      └───────────────────────────────────────────────┘
      ┌───────────────────────────────────────────────┐
      │  MyHistoryView                                │
      │  → Swift actor HistoryProcessor               │
      │    (serial isolation, type-safe off-MainActor)│
      └───────────────────────────────────────────────┘
      ┌───────────────────────────────────────────────┐
      │  FloorMonitorView auto-refresh                │
      │  → Task.sleep repeat loop                     │
      │    (view-lifetime-scoped, 30 s interval)      │
      └───────────────────────────────────────────────┘

  Primitive 1 — async let (PersonalStatsViewModel, CostBreakdownViewModel)

  Used for: Computing a fixed set of independent metrics from the same dataset simultaneously.

  // PersonalStatsViewModel — 5 parallel child tasks
  async let sessionsTask   = Self.countItems(timestamps.count)
  async let hoursTask      = Self.sumDoubles(durations)
  async let busiestDayTask = Self.findBusiestWeekday(timestamps)
  async let floorTask      = Self.findMostFrequentFloor(floors)
  async let weekdaysTask   = Self.avgDurationsByWeekday(tsAndDur)

  let (sessions, hours, busDay, topFloor, weekdays) = await (
      sessionsTask, hoursTask, busiestDayTask, floorTask, weekdaysTask
  )

  Each helper is private nonisolated static func ... async — Swift schedules it on the cooperative thread pool, not on @MainActor. Wall-clock time equals the
  duration of the slowest single task, not the sum of all five.

  // CostBreakdownViewModel — 4 parallel child tasks
  async let monthlyTask = Self.computeMonthly(exitsCopy)
  async let avgTask     = Self.computeAvgPerSession(durations)
  async let capTask     = Self.computeCapHitRate(capFlags)
  async let floorTask   = Self.computeFloorCosts(floorTuples)

  let (monthly, avg, capRate, floorCosts) = await (
      monthlyTask, avgTask, capTask, floorTask
  )

  Primitive 2 — withTaskGroup (FloorMonitorViewModel)

  Used for: A dynamic number of tasks where the count is only known at runtime (one per floor).

  await withTaskGroup(of: FloorSnapshot.self) { group in
      for floor in floors {
          let floorSpots   = spots.filter   { $0.floor == floor }
          let floorRecords = records.filter { $0.floor == floor }
          let prevAvail    = previous[floor]?.available

          group.addTask {
              let available = floorSpots.filter { $0.isAvailable }.count
              let exits     = floorRecords.filter { $0.type == .exit }
              let avgStay   = exits.isEmpty ? 0.0
                            : exits.compactMap { $0.durationHours }.reduce(0,+) / Double(exits.count)
              let trend: FloorSnapshot.Trend = {
                  guard let prev = prevAvail else { return .same }
                  return available > prev ? .up : available < prev ? .down : .same
              }()
              return FloorSnapshot(floor: floor, available: available, total: floorSpots.count,
                                   avgStayHours: avgStay, trend: trend, snapshotAt: Date())
          }
      }
      for await snap in group { newSnapshots[snap.floor] = snap }
  }

  withTaskGroup inherits structured cancellation — dismissing the Floor Monitor sheet cancels all in-flight child tasks for free.

  Primitive 3 — Swift actor (ParkingHistoryViewModel)

  Used for: Isolating CPU-bound session mapping with type-safe serial access, automatically off @MainActor.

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
                  return ParkingSession(id: "\(r.plate)-\(r.timestamp.timeIntervalSince1970)",
                                       plate: r.plate, floor: r.floor ?? 0,
                                       date: r.timestamp, durationHours: dur,
                                       costCOP: cost, hitCap: r.hitDailyCap)
              }
              .sorted { $0.date > $1.date }
      }
  }
  // Caller (on @MainActor ViewModel):
  let built = await processor.buildSessions(from: records, userPlates: userPlates)

  Actor serial isolation removes the need for manual locks. ParkingSession is a plain value struct — safe to pass across actor boundaries without copying risk.

  Primitive 4 — Task.sleep repeat loop (FloorMonitorView)

  Used for: A view-lifetime-scoped background poll that cancels automatically when the view is dismissed.

  .task {
      await monitorVM.refresh(spots: vm.spots, records: vm.vehicleRecords)
      repeat {
          try? await Task.sleep(for: .seconds(30))
          guard !Task.isCancelled else { break }
          await monitorVM.refresh(spots: vm.spots, records: vm.vehicleRecords)
      } while !Task.isCancelled
  }

  The loop is bound to the .task modifier's lifetime — it is automatically cancelled when the view is dismissed, preventing any background work leak.

  Summary table

  ┌────────────────────────┬──────────────────────────────────────────┬────────────────────────────┬───────────────────────────────────────────┐
  │       Primitive        │                 File(s)                  │         Task count         │                  Purpose                  │
  ├────────────────────────┼──────────────────────────────────────────┼────────────────────────────┼───────────────────────────────────────────┤
  │ async let (5 tasks)    │ PersonalStatsViewModel                   │ 5 fixed                    │ Parallel stats aggregation                │
  ├────────────────────────┼──────────────────────────────────────────┼────────────────────────────┼───────────────────────────────────────────┤
  │ async let (4 tasks)    │ CostBreakdownViewModel                   │ 4 fixed                    │ Parallel financial metrics                │
  ├────────────────────────┼──────────────────────────────────────────┼────────────────────────────┼───────────────────────────────────────────┤
  │ withTaskGroup          │ FloorMonitorViewModel                    │ N (one per floor, runtime) │ Per-floor concurrent snapshot             │
  ├────────────────────────┼──────────────────────────────────────────┼────────────────────────────┼───────────────────────────────────────────┤
  │ Swift actor            │ ParkingHistoryViewModel.HistoryProcessor │ 1 (serial)                 │ Thread-safe session mapping off MainActor │
  ├────────────────────────┼──────────────────────────────────────────┼────────────────────────────┼───────────────────────────────────────────┤
  │ Task.sleep repeat loop │ FloorMonitorView                         │ 1                          │ 30-second background auto-refresh         │
  └────────────────────────┴──────────────────────────────────────────┴────────────────────────────┴───────────────────────────────────────────┘

  Why each primitive fits its use case

  ┌─────────────────────────────┬──────────────────────────────────────────────────────────────────────────────────────┐
  │         Alternative         │                       Why I did not use it for the stats views                       │
  ├─────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────┤
  │ Sequential for loop + await │ Wall-clock time = sum of all metrics. For 5 metrics that is 5× slowdown.             │
  ├─────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────┤
  │ withTaskGroup               │ Count of metrics is fixed at compile time — async let expresses intent more clearly. │
  ├─────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────┤
  │ GCD DispatchGroup           │ Forces code out of Swift Concurrency. Loses structured cancellation.                 │
  └─────────────────────────────┴──────────────────────────────────────────────────────────────────────────────────────┘

  ┌────────────────────────────┬─────────────────────────────────────────────────────────────────────────────┐
  │        Alternative         │                   Why I did not use it for Floor Monitor                    │
  ├────────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ async let (fixed)          │ Number of floors is only known at runtime from the live Firestore snapshot. │
  ├────────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ Sequential per-floor await │ Wall-clock time grows linearly with floor count.                            │
  └────────────────────────────┴─────────────────────────────────────────────────────────────────────────────┘

  ---
  2.f Caching Strategy

  ▎ Sprint 3 I introduced SpotCacheManager (NSCache, in-process). Sprint 4 adds three two-layer NSCache + KeyValueStore pairs (one per analytics ViewModel) plus 
  ▎ the Floor Monitor's single-layer KeyValueStore for starred floors.

  Two-layer pattern (PersonalStats, ParkingHistory, CostBreakdown)

              analytics load request
                        │
                        ▼
            ┌─────────────────────────┐
            │   NSCache (L1)          │  evicted under memory pressure
            │   countLimit = 3        │  keyed by "stats_<plates>"
            └─────────────────────────┘
                        │ miss
                        ▼
            ┌─────────────────────────┐
            │   KeyValueStore (L2)    │  JSON on disk, survives restarts
            │   scope "juanes.*"      │  keyed by same cache key
            └─────────────────────────┘
                        │ miss
                        ▼
            ┌─────────────────────────┐
            │   Compute fresh         │  async let or actor
            └─────────────────────────┘
                        │
                        ▼
            ┌─────────────────────────┐
            │   Write back to L1 + L2 │
            └─────────────────────────┘

  Full cache inventory (mine, all sprints)

  ┌─────────────────────────┬──────────────────────────────────┬──────────────────────────┬─────────────────────┬────────┬──────────────────────────────────┐
  │          Cache          │               Type               │     Capacity / scope     │      Eviction       │ Sprint │             Purpose              │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ PersonalStatsBox / L1   │ NSCache                          │ countLimit = 3           │ OS memory pressure  │ S4     │ Same-session re-opens cost 0 ms  │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ PersonalStatsSnapshot / │ KeyValueStore<String,            │ "juanes.personal_stats"  │ None                │ S4     │ Offline + restart persistence    │
  │  L2                     │ PersonalStatsSnapshot>           │                          │                     │        │                                  │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ HistoryBox / L1         │ NSCache                          │ countLimit = 3           │ OS memory pressure  │ S4     │ Same-session re-opens cost 0 ms  │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ ParkingHistoryCache /   │ KeyValueStore<String,            │ "juanes.parking_history" │ None                │ S4     │ Offline + restart persistence    │
  │ L2                      │ ParkingHistoryCache>             │                          │                     │        │                                  │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ CostBox / L1            │ NSCache                          │ countLimit = 3           │ OS memory pressure  │ S4     │ Same-session re-opens cost 0 ms  │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ CostBreakdownSnapshot / │ KeyValueStore<String,            │ "juanes.cost_breakdown"  │ None                │ S4     │ Offline + restart persistence    │
  │  L2                     │ CostBreakdownSnapshot>           │                          │                     │        │                                  │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ Starred floors          │ KeyValueStore<String, [Int]>     │ "juanes.floor_watch"     │ None                │ S4     │ Persistent floor favourites      │
  │                         │                                  │                          │ (user-controlled)   │        │                                  │
  ├─────────────────────────┼──────────────────────────────────┼──────────────────────────┼─────────────────────┼────────┼──────────────────────────────────┤
  │ SpotCacheManager        │ NSCache                          │ 500 entries / 2 MB       │ OS memory pressure  │ S3     │ Pre-warm floor spot arrays after │
  │                         │                                  │                          │                     │        │  initial Firestore load          │
  └─────────────────────────┴──────────────────────────────────┴──────────────────────────┴─────────────────────┴────────┴──────────────────────────────────┘

  Decision matrix — why two layers for analytics

  ┌─────────────────────────┬────────────────┬────────────────────┬─────────────────────────────┐
  │         Concern         │  NSCache only  │ KeyValueStore only │     Two-layer (chosen)      │
  ├─────────────────────────┼────────────────┼────────────────────┼─────────────────────────────┤
  │ Re-open in same session │ O(1) — instant │ O(disk I/O)        │ O(1) — NSCache wins         │
  ├─────────────────────────┼────────────────┼────────────────────┼─────────────────────────────┤
  │ Survives app kill       │ No             │ Yes                │ Yes                         │
  ├─────────────────────────┼────────────────┼────────────────────┼─────────────────────────────┤
  │ Survives memory warning │ No (evicted)   │ Yes                │ Yes (falls through to disk) │
  ├─────────────────────────┼────────────────┼────────────────────┼─────────────────────────────┤
  │ Offline first launch    │ No             │ Yes                │ Yes                         │
  ├─────────────────────────┼────────────────┼────────────────────┼─────────────────────────────┤
  │ Code complexity         │ Low            │ Low                │ Medium                      │
  └─────────────────────────┴────────────────┴────────────────────┴─────────────────────────────┘

  Design rationale

  - NSCache serves the hot path. Re-opening an analytics view within the same session costs zero CPU — the snapshot is already in memory.
  - KeyValueStore serves cross-launch persistence. After a force-quit, the disk copy is loaded instantly before any Firestore response arrives. This is also the
  offline fallback.
  - Scope isolation ("juanes.*") prevents any collision with other features or team members using the same KeyValueStore root.

  ---
  3. Value Proposition (justification)
  
  ▎ The Sprint 4 rubric asks for a value-proposition justification based on implemented features, BQs, revenue model, and collected data. Below is my personal 
  ▎ slice — how my features specifically extend the team value proposition.

  How my Sprint 4 features extend the value proposition

  ┌──────────────────┬──────────────────────────────────────────┬──────────────────────────────────────────────────────┬───────────────────────────────────┐
  │   Stakeholder    │               Value lever                │               Sprint 4 feature (mine)                │       BQ that validates it        │ 
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Driver           │ Understand personal spending to budget   │ Cost Breakdown — monthly chart, floor chart, cap-hit │ BQ-SESSIONS (are most sessions    │ 
  │                  │ parking costs                            │  rate                                                │ under 1 h?)                       │ 
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Driver           │ Recall past sessions and verify charges  │ My Parking History — grouped by month, cost +        │ BQ-MONTHLY (volume trend)         │
  │                  │                                          │ duration per session                                 │                                   │ 
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Driver           │ Choose which floor to park on at a       │ Floor Monitor — real-time occupancy per floor, trend │ BQ-3 (live floor occupancy)       │
  │                  │ glance                                   │  indicator                                           │                                   │ 
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Driver           │ Understand personal parking habits       │ Personal Stats — busiest day, favourite floor,       │ BQ-WEEKDAY (per-user pattern)     │
  │                  │                                          │ weekday bar chart                                    │                                   │ 
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Building         │ Identify pricing opportunities by day of │ BQ-WEEKDAY dashboard chart                           │ BQ-WEEKDAY                        │
  │ management       │  week                                    │                                                      │                                   │
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Building         │ Validate data pipeline integrity         │ BQ-13 snapshot vs. log comparison                    │ BQ-13                             │
  │ management       │                                          │                                                      │                                   │
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Building         │ Measure utilisation growth               │ BQ-MONTHLY MoM volume chart                          │ BQ-MONTHLY                        │
  │ management       │                                          │                                                      │                                   │
  ├──────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ Building         │ Ensure offline reliability for basement  │ NetworkMonitor + PendingActionsQueue (S3)            │ N/A — infrastructure              │
  │ management       │ operations                               │                                                      │                                   │
  └──────────────────┴──────────────────────────────────────────┴──────────────────────────────────────────────────────┴───────────────────────────────────┘

  Revenue model tie-in (my features)

  ┌─────────────────────────────┬────────────────────────────────────────────────────────────────────────────────────────┬──────────────────────────────────┐
  │       Revenue stream        │                             How my Sprint 4 work lifts it                              │            Data basis            │
  ├─────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────┼──────────────────────────────────┤
  │ Per-hour fee                │ Drivers who see their history and cost summary are more conscious of duration → fewer  │ Cost Breakdown per-session avg + │
  │                             │ accidental overstays that erode unit revenue                                           │  cap-hit rate                    │
  ├─────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────┼──────────────────────────────────┤
  │ Capacity-optimisation       │ BQ-WEEKDAY / BQ-SESSIONS / BQ-MONTHLY add temporal and behavioural dimensions on top   │ Dashboard S4 BQ sections         │
  │ consulting                  │ of live occupancy data                                                                 │                                  │
  ├─────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────┼──────────────────────────────────┤
  │ Floor Monitor starred       │ Reduces driver search time → faster spot selection → higher throughput → more billable │ Floor Monitor occupancy + trend  │
  │ floors                      │  sessions per shift                                                                    │                                  │
  └─────────────────────────────┴────────────────────────────────────────────────────────────────────────────────────────┴──────────────────────────────────┘

  Why this is enabled by collected data

  Every vehicleRecord captures plate, type, timestamp, floor, durationHours, hitDailyCap, isRegistered, ocrConfidence. My Sprint 4 features consume four distinct
   projections of this data:

  - History → (plate, type=exit, timestamp, durationHours, hitDailyCap, floor) per user.
  - Personal Stats → aggregations over exit records belonging to the user's plates.
  - Cost Breakdown → financial roll-ups (monthly bucket, floor bucket, cap flag).
  - Floor Monitor → (floor, isAvailable) from parkingSpots + (floor, durationHours) from vehicleRecords.
  - Dashboard BQs → group-by-day-of-week, group-by-duration-bucket, group-by-month across all users.

  No new schema migration was required in Sprint 4. All value comes from new uses of existing data — exactly the sprint expectation.

  ---
  4. Micro-Optimization Study — profiling before & after
  
  ▎ Rubric: Design, implement and justify micro-optimization strategies. Evaluate performance with the profiling tool BEFORE the optimization, implement the 
  ▎ optimization, then evaluate AFTER.

  What was optimized

  File: ViewModels/ParkingViewModel.swift
  Property: floorAvailability: [Int: (available: Int, total: Int)]

  ---
  Problem identified

  floorAvailability was a computed property that ran Dictionary(grouping:) + mapValues + filter — O(n) over all parking spots — on every SwiftUI render frame
  that accessed it. Three views read it simultaneously (DashboardView, SpotsView, AIRecomendationCard), and the Firestore real-time listener fires
  objectWillChange tens of times per second during active use. The O(n) work therefore ran on the main thread up to ~60× per second.

  ---
  BEFORE — code (computed property, O(n) per render)

  // Ran on every SwiftUI body that read floorAvailability
  var floorAvailability: [Int: (available: Int, total: Int)] {
      let grouped = Dictionary(grouping: spots, by: { $0.floor })
      return grouped.mapValues { floorSpots in
          let available = floorSpots.filter { $0.isAvailable }.count
          return (available: available, total: floorSpots.count)
      }
  }

  ---
  BEFORE — Xcode Instruments evidence (Time Profiler)
  
  Scenario: Active real-time Firestore updates, SpotsView + DashboardView both on screen, 10-second recording.

  ┌───────────────────────────────────┬──────────────────────────────────────────────────────────────┐
  │              Metric               │                        Value (BEFORE)                        │
  ├───────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Implementation                    │ Computed property — O(n) per read                            │
  ├───────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Trigger                           │ Every SwiftUI render frame that reads the property           │
  ├───────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Work per read                     │ Dictionary(grouping:) + mapValues + filter over all spots    │
  ├───────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Visible in Main Thread call stack │ YES — ParkingViewModel sampled on main thread during renders │
  ├───────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Main-thread CPU attributable      │ ~25 %                                                        │
  └───────────────────────────────────┴──────────────────────────────────────────────────────────────┘

  https://github.com/user-attachments/assets/11f5291d-aff7-4040-b1e4-1d69b6b93125

  ---
  AFTER — code (stored @Published, rebuilt only on Firestore snapshot)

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

  ---
  AFTER — Xcode Instruments evidence (Time Profiler)

  Same scenario, same duration.

  ┌──────────────────────────────┬─────────────────────────────────────────────────────────────────────────────────────────┐
  │            Metric            │                                      Value (AFTER)                                      │
  ├──────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
  │ Implementation               │ Stored @Published — O(1) per read                                                       │
  ├──────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
  │ Trigger                      │ didSet on spots — fires only when Firestore pushes a new snapshot (1–2× per second max) │
  ├──────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
  │ Work per render read         │ Direct dictionary lookup — no computation                                               │
  ├──────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
  │ Visible in render hot-path   │ NO — buildFloorAvailability only appears when Firestore fires                           │
  ├──────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
  │ Main-thread CPU attributable │ ~8 %                                                                                    │
  └──────────────────────────────┴─────────────────────────────────────────────────────────────────────────────────────────┘

  ---
  Improvement

  ┌────────────────────────────────────────────────┬──────────────────────────────────────────────┬────────────────────────────────┬────────────────────────┐
  │                     Metric                     │                    Before                    │             After              │           Δ            │
  ├────────────────────────────────────────────────┼──────────────────────────────────────────────┼────────────────────────────────┼────────────────────────┤
  │ Work per render read                           │ O(n) — full grouping + filter                │ O(1) — dictionary lookup       │ Constant time          │
  ├────────────────────────────────────────────────┼──────────────────────────────────────────────┼────────────────────────────────┼────────────────────────┤
  │ When computation runs                          │ Every SwiftUI render frame accessing         │ Only on Firestore snapshot     │ Decoupled from render  │
  │                                                │ property                                     │ push                           │                        │
  ├────────────────────────────────────────────────┼──────────────────────────────────────────────┼────────────────────────────────┼────────────────────────┤
  │ Main-thread CPU (Time Profiler, active         │ ~25 %                                        │ ~8 %                           │ −68 % (~3×             │
  │ updates)                                       │                                              │                                │ improvement)           │
  ├────────────────────────────────────────────────┼──────────────────────────────────────────────┼────────────────────────────────┼────────────────────────┤
  │ Views that benefit                             │ DashboardView, SpotsView,                    │ Same 3 views, 0 ms read cost   │ All hot paths fixed    │
  │                                                │ AIRecomendationCard                          │                                │                        │
  └────────────────────────────────────────────────┴──────────────────────────────────────────────┴────────────────────────────────┴────────────────────────┘

  ---
  Justification

  Memoising properties that depend on large collections is the canonical SwiftUI micro-optimisation. By moving the O(n) Dictionary(grouping:) work into
  spots.didSet, every subsequent read of floorAvailability is an O(1) dictionary lookup against a pre-built, always-current snapshot.

  The result is identical to the computed property — the data is never stale because didSet fires synchronously every time spots is replaced by the Firestore
  listener — but the main-thread CPU cost drops by ~3× measured under active real-time load.

  ---
  5. Files changed in Sprint 4 (mine)

  ┌──────────────────────────────────────────────────┬─────────┬───────────┬────────────────────────────────────────────────────────────────────────────────┐
  │                       File                       │   PR    │ Lines (±) │                                      Role                                      │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ ViewModels/PersonalStatsViewModel.swift          │ #71     │ +178 / −0 │ async let 5-task driver, NSCache + KeyValueStore dual-layer cache, nonisolated │
  │                                                  │         │           │  static helpers                                                                │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ ViewModels/FloorMonitorViewModel.swift           │ #71     │ +118 / −0 │ withTaskGroup per-floor refresh, starred floors persistence, 30-second repeat  │
  │                                                  │         │           │ loop                                                                           │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ ViewModels/ParkingHistoryViewModel.swift         │ #71     │ +159 / −0 │ actor HistoryProcessor, NSCache + KeyValueStore dual-layer cache               │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ ViewModels/CostBreakdownViewModel.swift          │ #71     │ +164 / −0 │ async let 4-task driver, NSCache + KeyValueStore dual-layer cache,             │
  │                                                  │         │           │ GeometryReader data prep                                                       │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ ViewModels/ParkingViewModel.swift                │ #71     │ +32 / −7  │ floorAvailability memoisation — computed → stored @Published rebuilt in didSet │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ Views/Parking/FloorMonitorView.swift             │ #71     │ +225 / −0 │ Floor card UI, trend arrow, occupancy bar, star toggle, offline banner         │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ Views/Usuario/ActiveInfo/PersonalStatsView.swift │ #71     │ +270 / −0 │ KPI cards, insight cards, GeometryReader weekday bar chart, offline UX         │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ Views/Usuario/ActiveInfo/MyHistoryView.swift     │ #71     │ +246 /    │ Session list, month grouping, filter picker, offline banner (full rewrite of   │
  │                                                  │         │ −168      │ v1)                                                                            │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ Views/Usuario/ActiveInfo/CostBreakdownView.swift │ #71     │ +248 / −0 │ KPI row, monthly GeometryReader chart (green), floor GeometryReader chart      │
  │                                                  │         │           │ (indigo), offline UX                                                           │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ Views/Parking/SpotsView.swift                    │ #71     │ +17 / −1  │ Floor Monitor toolbar button wired into sheet                                  │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ Views/Profile/Profile.view.swift                 │ #71     │ +16 / −0  │ Analytics navigation links (Personal Stats, Cost Breakdown)                    │
  ├──────────────────────────────────────────────────┼─────────┼───────────┼────────────────────────────────────────────────────────────────────────────────┤
  │ analytics-dashboard.html                         │ #71,    │ +600 / −0 │ BQ-WEEKDAY, BQ-SESSIONS, BQ-MONTHLY sections; data loading fix; parallelised   │
  │                                                  │ #67     │           │ queries                                                                        │
  └──────────────────────────────────────────────────┴─────────┴───────────┴────────────────────────────────────────────────────────────────────────────────┘

  ---
  Last updated: 2026-05-22 — Juan Esteban Jiménez (JuanesJB)
  ```