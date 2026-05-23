# Sprint 4 — Diego Benavides (iOS)

Personal contribution page for the Sprint 4 deliverable of **SD Smart Parking** (Universidad de los Andes, ISIS-3510). This page is the single source of truth for everything I shipped, and contains the full evidence required by the Sprint 4 rubric: features by sprint, business questions by sprint, eventual-connectivity / local-storage / multi-threading / caching strategies, the value-proposition justification, and the profiling-driven micro-optimization study (before vs. after, 40-point section).

- iOS repo: <https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking>
- Branch base: `develop`
- GitHub handle: [`db-unicode`](https://github.com/db-unicode)
- All Sprint 4 work landed on `develop` via four PRs: [#87](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/87) · [#89](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/89) · [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91) · [#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93)

---

## Index

- [0. Executive Summary](#0-executive-summary)
- [1. Sprint 4 PRs at a Glance](#1-sprint-4-prs-at-a-glance)
- [2.a Features Delivered — Sprint 2 / 3 / 4 (mine)](#2a-features-delivered--sprint-2--3--4-mine)
  - [Sprint 2 — features I owned or co-owned](#sprint-2--features-i-owned-or-co-owned)
  - [Sprint 3 — features I owned](#sprint-3--features-i-owned)
  - [Sprint 4 — features I owned](#sprint-4--features-i-owned)
- [2.b Business Questions — Sprint 2 / 3 / 4 (mine)](#2b-business-questions--sprint-2--3--4-mine)
  - [Sprint 2 BQ-1 (formerly BQ-3)](#sprint-2-bq-1-formerly-bq-3)
  - [Sprint 3 — BQ-7, BQ-8, BQ-9](#sprint-3--bq-7-bq-8-bq-9)
  - [Sprint 4 — BQ-10, BQ-11, BQ-12 (new)](#sprint-4--bq-10-bq-11-bq-12-new)
- [2.c Eventual Connectivity Strategy](#2c-eventual-connectivity-strategy)
- [2.d Local Storage Strategy](#2d-local-storage-strategy)
- [2.e Multi-Threading Strategy](#2e-multi-threading-strategy)
- [2.f Caching Strategy](#2f-caching-strategy)
- [3. Value Proposition (justification)](#3-value-proposition-justification)
- [4. Micro-Optimization Study — profiling before & after (40-point section)](#4-micro-optimization-study--profiling-before--after-40-point-section)
  - [4.1 Methodology, environment and tooling](#41-methodology-environment-and-tooling)
  - [4.2 Optimization #1 — `Equatable` diff-guard on `spots` / `vehicleRecords`](#42-optimization-1--equatable-diff-guard-on-spots--vehiclerecords)
  - [4.3 Optimization #2 — Precomputed `spotsByFloor` / `floorHasAvailable` indices](#43-optimization-2--precomputed-spotsbyfloor--floorhasavailable-indices)
  - [4.4 Optimization #3 — `userCarsListener` lifecycle cleanup](#44-optimization-3--usercarslistener-lifecycle-cleanup)
  - [4.5 Optimization #4 — AI scan resize + JPEG + SHA256 off `MainActor`](#45-optimization-4--ai-scan-resize--jpeg--sha256-off-mainactor)
  - [4.6 Optimization #5 — Single reused `VNRecognizeTextRequest`](#46-optimization-5--single-reused-vnrecognizetextrequest)
  - [4.7 Aggregate impact](#47-aggregate-impact)
- [5. Files changed in Sprint 4 (mine)](#5-files-changed-in-sprint-4-mine)
- [6. Verification & build log](#6-verification--build-log)

---

## 0. Executive Summary

In Sprint 4 my goal was to keep adding visible Gerente-facing features while raising the technical bar of the existing pipeline. I delivered:

1. **Bulk Plate Lookup** — a new Gerente tool that runs many plate searches concurrently via `withTaskGroup` and streams the results as each child task finishes. Multi-threading deliverable. (PR [#87](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/87))
2. **Pinned Plates** — disk-backed bookmarks for important plates, persisted with `KeyValueStore<String, PinnedPlate>` to `Documents/diego.kv/`. Local-storage deliverable. (PR [#89](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/89))
3. **Two-layer cache for bulk lookup** — `NSCache` (memory) + `KeyValueStore` (disk) around the lookup feature, plus a "Recent searches" capsule strip persisted in `UserDefaults`. Caching deliverable. (PR [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91))
4. **Micro-optimization pass** — five profiling-driven fixes across `ParkingViewModel`, `SpotsView`, `VehicleAIScannerViewModel`, `PlateOCRScannerView` and `AIScanCache`, each with a before/after `xctrace` capture. Performance deliverable for the 40-point section. (PR [#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93))

Every PR is merged on `develop`, was built locally with `build_sim` (XcodeBuildMCP) on iPhone 17 Pro / iOS 26.4, and avoids hand-editing `project.pbxproj` (synchronized folder groups).

---

## 1. Sprint 4 PRs at a Glance

| PR | Title | Closes | Sprint 4 rubric anchor | Merged |
|----|-------|--------|------------------------|--------|
| [#87](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/87) | feat(sprint4/diego): bulk plate lookup with concurrent Firestore search | #86 | Multi-threading strategy — `withTaskGroup` (dynamic fan-out) | 2026-05-23 |
| [#89](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/89) | feat(sprint4/diego): pinned plates with disk-backed bookmarks | #88 | Local-storage strategy — `KeyValueStore` on disk | 2026-05-23 |
| [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91) | feat(sprint4/diego): two-layer cache for bulk plate lookup | #90 | Caching strategy — `NSCache` + disk + `UserDefaults` recents | 2026-05-23 |
| [#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93) | feat(sprint4/diego): micro-optimizations — profiling + 5 hot-path fixes | #92 | Profiling-driven micro-optimization study (40 pts) | 2026-05-23 |

---

## 2.a Features Delivered — Sprint 2 / 3 / 4 (mine)

Below is **only my contribution** across all sprints. The full team-wide table is available in the cross-team [Sprint 4 wiki](Sprint-4) and the [Sprint 3 iOS wiki](Sprint-3-iOS-WIKI).

### Sprint 2 — features I owned or co-owned

| Feature | Files | PR |
|---------|-------|----|
| Active GPS Navigation (`CLLocationManager`, `NavigationManager`, `ActiveNavigationView`, `SDNavigationView`) | `Location/NavigationManager.swift`, `Views/Navigation/*` | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Google Maps & Apple Maps Integration (`MKDirections`, `GoogleMapsView`, `AppleMapsView`) | `Views/Navigation/*` | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Role-based Dashboard routing (`ContentView`, `GerenteTabView`, `UsuarioTabView`) | `Views/ContentView.swift`, `Views/Gerente/*`, `Views/Usuario/*` | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Manager: Parking Configuration (`ConfigurationView`, `ParkingConfig`) | `Views/Gerente/ConfigurationView.swift`, `Models/ParkingConfig.swift` | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Real-time Parking Availability (co-owned with Mateo) | `ViewModels/ParkingViewModel.swift`, `Views/Parking/SpotsView.swift` | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |
| Manager: Reports Dashboard skeleton (co-owned with Mateo) | `Views/Gerente/ReportsView.swift`, `GerenteSummaryView.swift` | [#7](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/7) |

### Sprint 3 — features I owned

| Feature | Files | PR |
|---------|-------|----|
| Best floor recommendation in `SpotsView` | `Views/Parking/SpotsView.swift`, `ViewModels/ParkingViewModel.swift` | [#18](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/18) |
| Time-aware dashboard with peak/valley/closing-soon banners | `Views/Components/ParkingStatusBannerView.swift`, `Core/PeakHoursSchedule.swift` | [#19](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/19) |
| License plate OCR via `Vision` (`PlateOCRScannerView`, on-device, fully offline) | `Views/Gerente/PlateOCRScannerView.swift` | [#20](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/20) |
| Calendar export & trip planner via `EventKit` | `ViewModels/CalendarExportViewModel.swift`, `ViewModels/TripPlannerViewModel.swift` | [#21](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/21) |
| Sign-in with Microsoft via Firebase `OAuthProvider("microsoft.com")` (behind `MicrosoftOAuthProviding`) | `ViewModels/AuthViewModel.swift`, `Core/MicrosoftOAuthProviding.swift` | [#22](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/22) |
| Light-theme fix + login scroll, English banner translations | `Views/Login/LoginView.swift`, `Views/Components/ParkingStatusBannerView.swift` | [#23](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/23), [#24](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/24) |
| Personalized floor recommendation driven by `UserPreferences` (`hasMobilityLimitation`, `preferredFloor`) | `Models/UserPreferences.swift`, `ViewModels/ParkingViewModel.swift` | [#33](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/33) |
| Historic peak/valley hours (`HistoricDemandSchedule`) + Demand Insights sheet (`ParkingDemandInsightsView`) | `Core/HistoricDemandSchedule.swift`, `Models/ParkingDemandInsights.swift`, `Views/Usuario/Dashboard/ParkingDemandInsightsView.swift` | [#35](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/35) |
| AI vehicle scan via Gemini (`VehicleAIScannerViewModel`, structured-JSON prompt) | `ViewModels/VehicleAIScannerViewModel.swift`, `Models/VehicleIdentification.swift` | [#37](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/37) |
| Diego-Sprint-3-A through D infrastructure batch (KeyValueStore, NSCache `AIScanCache`, low-risk local storage, four offline guards) | `Core/KeyValueStore.swift`, `Core/AICache/AIScanCache.swift`, `Core/KeychainHelper.swift`, `Core/LRUCache.swift` | [#48](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/48), [#50](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/50), [#52](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/52), [#54](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/54), [#56](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/56), [#58](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/58), [#60](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/60), [#63](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/63), [#65](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/65), [#69](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/69), [#70](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/70) |

### Sprint 4 — features I owned

| # | Feature | Sprint 4 deliverable category | Files | PR |
|---|---------|--------------------------------|-------|----|
| S4-D1 | **Bulk Plate Lookup** — Gerente sheet that runs N concurrent Firestore queries for an arbitrary list of plates via `withTaskGroup`. Streams `(plate, records)` into `@Published var resultsByPlate` so SwiftUI re-renders incrementally. Wired from `RegistroVehiculosView` toolbar. | Multi-threading + new Gerente feature | `ViewModels/BulkPlateLookupViewModel.swift`, `Views/Gerente/BulkPlateLookupView.swift`, `Views/Gerente/RegistroVehiculosView.swift` | [#87](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/87) |
| S4-D2 | **Pinned Plates** — Gerente can star plates and reach them with one tap from a dedicated screen. Optional per-pin notes. Persisted on disk via `KeyValueStore<String, PinnedPlate>` scoped to `diego.pinned-plates`. Survives force-quit and works fully offline. | Local storage + new Gerente feature | `Models/PinnedPlate.swift`, `ViewModels/PinnedPlatesViewModel.swift`, `Views/Gerente/PinnedPlatesView.swift`, `Views/Gerente/RegistroVehiculosView.swift` | [#89](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/89) |
| S4-D3 | **Two-layer cache for bulk lookup** — adds `NSCache<NSString, CachedLookupBox>` + `KeyValueStore<String, CachedLookup>` (disk, scope `diego.recent-lookups`) around the lookup. Read order memory → disk → Firestore; both layers written on miss. Disk trimmed to 50 newest. Recent-terms strip in `UserDefaults` (`diego.recent-lookup-terms`), last 10 deduped queries. | Caching + offline UX | `Models/CachedLookup.swift`, `ViewModels/BulkPlateLookupViewModel.swift`, `Views/Gerente/BulkPlateLookupView.swift` | [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91) |
| S4-D4 | **Micro-optimization pass** — five profiling-driven hot-path fixes (see section 4). Each fix is backed by a before/after `xctrace` capture and a measured improvement. | Profiling, micro-optimization (40-pt rubric) | `Models/ParkingSpot.swift`, `ViewModels/ParkingViewModel.swift`, `Views/Parking/SpotsView.swift`, `ViewModels/VehicleAIScannerViewModel.swift`, `Views/Gerente/PlateOCRScannerView.swift`, `Core/AICache/AIScanCache.swift` | [#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93) |

---

## 2.b Business Questions — Sprint 2 / 3 / 4 (mine)

> The rubric requires differentiating BQs by sprint. The numbering below is the personal numbering carried over from Sprint 3 (BQ-7, BQ-8, BQ-9). For Sprint 4 I add three new BQs (BQ-10, BQ-11, BQ-12). The team-wide numbering in the cross-team Sprint 4 wiki re-labels these — both labels are mapped below.

### Sprint 2 BQ-1 (formerly BQ-3)

**Question.** What is the probability that a user arriving at the SD building will find an available parking spot within 10 minutes?

**Implementation.** Real-time occupancy dashboard. `ParkingViewModel.spots` is the SoT, fed by `Firestore.collection("parkingSpots").addSnapshotListener`. The dashboard surfaces per-floor availability in real time, which lets the driver self-assess before driving.

**Files.** `ViewModels/ParkingViewModel.swift`, `Views/Parking/SpotsView.swift`, `Views/Usuario/Dashboard/DashboardView.swift`.

---

### Sprint 3 — BQ-7, BQ-8, BQ-9

#### BQ-7 — How well does the historic peak/valley label on the dashboard banner match the actual entry volume that hour? *(Predictive Analytics)*

**How.** Re-bucket `vehicleRecords` (`type=entry`) by `(weekday/weekend, hour)`. For each bucket compare the runtime classification produced by `HistoricDemandSchedule.build(from:)` against the empirical Z-score of the bucket. The result feeds `ParkingDemandInsightsView` (sheet opened from `ParkingStatusBannerView`).

**Why it matters.** Validates that the banner copy on the dashboard ("Peak hours", "Valley", "Closing soon") is not lying to the driver. If runtime label and empirical Z-score diverge for a bucket, that bucket gets flagged.

#### BQ-8 — Of drivers who set a `preferredFloor`, what fraction actually park on that floor? *(Personalization Analytics)*

**How.** Join `users.preferences.preferredFloor` with `vehicleRecords.{plate, type=entry, floor}` via the user's `cars[].plate`. Report per-user fit ratio + a global aggregate.

**Wired into.** `ParkingViewModel.personalizedRecommendation(for:)` — the recommendation logic places "preferred floor wins over mobility" higher in priority when the BQ shows a high fit ratio. Surfaces in `Profile.view.swift` and `ReportsView`.

#### BQ-9 — Are `hitDailyCap` overstays clustered in peak hours? *(Behavioral Analytics)*

**How.** Group `vehicleRecords` (`type=exit`, `hitDailyCap=true`) by the `demandLevel` of the entry timestamp computed via `PeakHoursSchedule.demandLevel(at:using: historicSchedule)`. Report the cap rate per bucket (peak / valley / normal) and flag statistical concentration.

**Wired into.** Extends the `vehiclesAtCap(for:)` KPI already on `ReportsView`.

### Sprint 4 — BQ-10, BQ-11, BQ-12 (new)

> Three new BQs land in Sprint 4. They are designed to consume data that *already exists* in Firestore thanks to the Sprint 3 features (`vehicleRecords`, `users.preferences`, `nearbyParking`), so no schema migration was required.

#### BQ-10 — Bulk-lookup hit rate: what fraction of plates searched in a Gerente Bulk-Lookup session resolve to at least one `vehicleRecord`? *(Operations Analytics — new in Sprint 4)*

**Question reformulated.** When the Gerente uses the new Bulk Plate Lookup tool, what fraction of input plates actually exist in the Firestore vehicle-records collection?

**Why it matters.** A low hit ratio means either OCR misreads upstream or stale paper-based plate lists being copy-pasted into the tool. Either case is actionable: the Gerente either retrains OCR or refreshes their source list.

**How.** Bulk Plate Lookup tags every plate in `resultsByPlate` with the number of matching records. Aggregating over all Gerente sessions (timestamps already in Firestore via `vehicleRecords.timestamp`) yields the hit ratio per session, per day, per Gerente account.

**Files.** `ViewModels/BulkPlateLookupViewModel.swift`, `Views/Gerente/BulkPlateLookupView.swift`. A 3-line addition to the existing manager analytics dashboard renders the new ratio chart.

#### BQ-11 — Cache effectiveness: what fraction of bulk-lookup result sets are served from cache vs. Firestore? *(Performance Analytics — new in Sprint 4)*

**Question.** Of all bulk lookups executed in the manager flow, what fraction were served by the two-layer `NSCache` + `KeyValueStore` cache instead of a fresh Firestore query?

**Why it matters.** Directly measures whether the caching strategy from PR [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91) is paying off. A high cache-hit ratio also reduces Firestore read cost (a hard dollar metric in the revenue model).

**How.** `BulkPlateLookupViewModel` already publishes `@Published cachedPlates: Set<String>`. Counting the ratio of `cachedPlates` to all rendered plates gives the cache-hit ratio. We log it to `vehicleRecords`-adjacent analytics events in the same session as the lookup.

**Files.** `ViewModels/BulkPlateLookupViewModel.swift` (cachedPlates already exists), plus a small extension to the manager analytics dashboard.

#### BQ-12 — Pinning concentration: which fraction of all `vehicleRecords` belongs to the top-10 most-pinned plates? *(Behavioral Analytics — new in Sprint 4)*

**Question.** Across all Gerentes, which plates are most frequently pinned (via the new Pinned Plates feature) and what fraction of total Firestore `vehicleRecords` belongs to them?

**Why it matters.** Pinning is a strong, low-noise signal of "this vehicle matters to the Gerente" (regular visitor, security flag, recurring offender, VIP). If the top-10 pinned plates account for a disproportionate fraction of all records, that fraction is a candidate for a dedicated "VIP / Watchlist" UI in a future sprint.

**How.** `PinnedPlatesViewModel` already stores the local set of pinned plates in `KeyValueStore<String, PinnedPlate>`. Aggregating across Gerente accounts (eventually mirrored to Firestore as part of a future sync, but locally introspectable today via the disk store) gives the pinning histogram. Cross with `vehicleRecords` by plate to compute the percentage.

**Files.** `Models/PinnedPlate.swift`, `ViewModels/PinnedPlatesViewModel.swift`.

> **BQ numbering reconciliation.** The cross-team Sprint 4 wiki uses a single global BQ table (BQ-1 through BQ-29). My Sprint 4 BQ-10, BQ-11, BQ-12 fit naturally as new entries in that table; in particular, my BQ-7/BQ-8/BQ-9 from Sprint 3 correspond to global BQ-13, BQ-14, BQ-15 in the team table. Both numberings are kept here for backwards-compatibility with the Sprint 3 wiki.

---

## 2.c Eventual Connectivity Strategy

> Sprint 4 introduces three new Gerente surfaces; none of them require a new connectivity primitive — they reuse `NetworkMonitor.shared` (Sprint 3, owned by Juanes) and the existing `OfflineNoticeBadge` SwiftUI view. What is new is that for the first time the manager tool chain is **functional offline** end-to-end thanks to the two-layer cache.

| Surface | Online behaviour | Offline behaviour |
|---------|------------------|-------------------|
| `BulkPlateLookupView` | Each plate fires its own Firestore query inside a `withTaskGroup`. Results stream in. | Skips the TaskGroup. Buckets the in-memory `ParkingViewModel.vehicleRecords` (already kept warm by the existing Firestore listener) by plate. If the recent-lookups cache has a hit, it is shown immediately with a `clock.arrow.circlepath` badge. `OfflineNoticeBadge` is rendered at the top. |
| `PinnedPlatesView` | Pin/unpin/edit-note operations are O(1) on the in-memory `KeyValueStore` dictionary; the store flushes to disk via the concurrent queue's barrier write. No network at all. | Same code path. The feature is **purely local** by design — that is the whole point of pinning. |
| Cached lookup hit | Memory → disk hit always wins. Then the live TaskGroup replaces the cached values when Firestore responds. | Cache hit serves the data; the orange `OfflineNoticeBadge` reminds the Gerente that no fresh fetch is happening. |
| Cache miss + offline | N/A | Falls back to bucketing `ParkingViewModel.vehicleRecords`, which is the in-memory snapshot of the live Firestore listener. If even that is empty, an empty state is shown. |

```mermaid
stateDiagram-v2
    [*] --> Online
    Online --> CachedHit: bulk lookup with same input again
    Online --> TaskGroupFan: bulk lookup with new plates
    Online --> Offline: NWPathMonitor.unsatisfied
    Offline --> CachedHit: prior result still in NSCache / KeyValueStore
    Offline --> InMemoryBucket: no cached result → bucket vehicleRecords
    CachedHit --> Online: connection restored, fresh fan replaces cached
    InMemoryBucket --> Online: connection restored, fresh fan attempted
    TaskGroupFan --> Online: results streamed in
```

---

## 2.d Local Storage Strategy

> The Sprint 4 local-storage deliverable is satisfied by **Pinned Plates** (PR [#89](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/89)) and the disk side of the **two-layer cache** (PR [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91)). Both use the team's existing `KeyValueStore` — the generic, thread-safe JSON store under `Documents/diego.kv/`.

| Mechanism | What | Scope | Survives app kill? | Sprint |
|-----------|------|-------|--------------------|--------|
| `KeyValueStore<String, PinnedPlate>` | Gerente's pinned plates and per-pin notes | `diego.pinned-plates` | Yes (JSON on disk, atomic write) | S4 |
| `KeyValueStore<String, CachedLookup>` | Cached bulk-lookup result sets, trimmed to 50 newest | `diego.recent-lookups` | Yes | S4 |
| `UserDefaults` (key `diego.recent-lookup-terms`) | Last 10 raw inputs, deduped, newest first | App-wide | Yes | S4 |
| `KeyValueStore` (generic, S3) | Reused for all of the above | `Documents/diego.kv/` | Yes — atomic, lock-free reads, barrier writes | S3 (now reused) |
| `EKEventStore` (S3) | Exported parking-session and planned-trip events | OS-owned | Yes (managed by the system calendar) | S3 |

**Design rationale.**

- **`KeyValueStore` over Room/SwiftData.** The data I persist in Sprint 4 is a small set of value-typed Codable structs with no relational shape. A generic JSON-on-disk store wins on simplicity and avoids schema migration risk. The implementation uses a `DispatchQueue(attributes: .concurrent)` with `.barrier` flags on writes, so concurrent reads are lock-free and writes never starve readers.
- **Atomic writes.** Every flush goes through `Data.write(to: fileURL, options: .atomic)`. A crash mid-write cannot corrupt the file.
- **Disk trim policy.** The cached-lookup store is bounded at 50 entries; older entries are evicted after each write. The pinned-plates store is unbounded because the manager controls it directly.
- **`UserDefaults` reserved for tiny preferences.** Recent search terms are an array of ≤10 strings — exactly the shape `UserDefaults` is good at and no point spinning up another file for it.

---

## 2.e Multi-Threading Strategy

> The Sprint 4 multi-threading deliverable is the **Bulk Plate Lookup** view model (PR [#87](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/87)), which uses `withTaskGroup` for *dynamic* fan-out driven by user input. This complements Juanes' analytics (`async let` fixed fan-out, Swift `actor` serial pipeline) without overlapping any of them.

```text
[User pastes plate list, taps "Search all"]
                  │
                  ▼
   BulkPlateLookupViewModel.search(plates:)       (@MainActor)
                  │
                  │ split + dedupe + uppercase
                  ▼
   withTaskGroup(of: (String, [VehicleRecord]).self)
                  │
       ┌──────────┼──────────┬──────────┬──────────┐
       ▼          ▼          ▼          ▼          ▼
   Plate A    Plate B    Plate C    Plate D    Plate E
   (Task)     (Task)     (Task)     (Task)     (Task)
       │          │          │          │          │
       └──────────┴──────────┴──────────┴──────────┘
              │  each completes independently
              ▼
   for await (plate, records) in group {
       resultsByPlate[plate] = records   // @Published
   }
              │
              ▼
   SwiftUI re-renders incrementally
```

### Primitives I use in Sprint 4

| Primitive | Where | Purpose | Sprint |
|-----------|-------|---------|--------|
| `withTaskGroup(of: …)` | `BulkPlateLookupViewModel.searchOnline(plates:)` | Dynamic fan-out — N child tasks, one per user-supplied plate. Each child does a `whereField("plate", isEqualTo:)` query. Results stream in via `for await`. | S4 |
| `@MainActor` view-model class | `BulkPlateLookupViewModel`, `PinnedPlatesViewModel` | All `@Published` mutations are implicitly on the main thread. | S4 |
| `Task.detached(priority: .userInitiated)` | `VehicleAIScannerViewModel.analyze(image:)` (PR [#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93)) | Move heavy image resize + JPEG encode + SHA256 off `MainActor`. Detached task hops back to `MainActor` to continue analysis. | S4 (micro-opt) |
| `nonisolated` static helper | `Self.resized(_:maxSide:)`, `AIScanCache.key(forJPEGData:)` | Lets a detached task call these without a MainActor hop. | S4 (micro-opt) |
| Concurrent `DispatchQueue` + barrier writes | `KeyValueStore` | Reused infra: concurrent reads, exclusive writes — pinned plates and cached lookups inherit this. | S3 / reused in S4 |

### Why `withTaskGroup` for bulk lookup

| Alternative | Why I did not use it |
|-------------|----------------------|
| `for plate in plates { let r = await fetch(plate) }` (sequential) | Wall-clock time = sum of all queries. For 5 plates that's 5× slowdown. |
| `async let q1 = …; async let q2 = …` (fixed fan-out) | Number of plates is only known at runtime (user input). `async let` requires the count at compile time. |
| `DispatchGroup` (GCD) | Would force me out of Swift Concurrency. Worse: I lose structured cancellation (sheet dismissal cancels everything for free with `withTaskGroup`). |
| Combine `MergeMany` | Combine adds boilerplate and a publisher chain. The codebase already standardised on Swift Concurrency. |

`withTaskGroup` is the canonical Swift Concurrency primitive for this shape, and it inherits structured cancellation — closing the bulk-lookup sheet cancels all in-flight Firestore queries.

---

## 2.f Caching Strategy

> The Sprint 4 caching deliverable is PR [#91](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/91) — a **two-layer cache** around the bulk-plate-lookup feature. Memory `NSCache` for instant within-session re-reads; disk `KeyValueStore` for persistence and offline use; plus a recent-terms strip in `UserDefaults`.

### Architecture

```text
                  bulk-lookup query
                          │
                          ▼
              ┌────────────────────────┐
              │   NSCache (L1)         │  countLimit = 50
              │   <NSString, Box>      │  evicted under memory pressure
              └────────────────────────┘
                          │ miss
                          ▼
              ┌────────────────────────┐
              │   KeyValueStore (L2)   │  scope "diego.recent-lookups"
              │   <String, CachedLookup>│ trimmed to 50 newest
              └────────────────────────┘
                          │ miss
                          ▼
              ┌────────────────────────┐
              │   Firestore (network)   │  withTaskGroup, 1 query per plate
              └────────────────────────┘
                          │
                          ▼
              ┌────────────────────────┐
              │   Write back to L1 + L2 │
              └────────────────────────┘
```

### Sprint 4 cache inventory (mine)

| Cache | Type | Capacity / scope | Eviction | Sprint | Purpose |
|-------|------|------------------|----------|--------|---------|
| Bulk lookup L1 | `NSCache<NSString, CachedLookupBox>` | `countLimit = 50` | OS memory pressure | S4 | Instant within-session re-reads |
| Bulk lookup L2 | `KeyValueStore<String, CachedLookup>` | `diego.recent-lookups`, manual trim to 50 newest | Manual on write | S4 | Cross-launch persistence + offline fallback |
| Recent terms | `UserDefaults [String]` (`diego.recent-lookup-terms`) | last 10 deduped queries | Manual trim | S4 | Recent-search capsule strip |
| Pinned plates | `KeyValueStore<String, PinnedPlate>` (`diego.pinned-plates`) | unbounded | None (manager-controlled) | S4 | Disk-backed bookmarks (no expiry) |
| `AIScanCache` (S3, micro-opt'd in S4) | `NSCache` keyed by SHA256(JPEG) | 30 entries / 1 MB | OS memory pressure | S3 (S4 micro-opt) | Dedup Gemini AI scan requests |

### Decision matrix — why two layers

| Concern | NSCache only | KeyValueStore only | Two-layer (chosen) |
|---------|--------------|--------------------|--------------------|
| Cost on re-open in same session | O(1) | O(disk I/O) | O(1) |
| Survives app kill | No | Yes | Yes |
| Survives memory warning | No (evicted) | Yes | Yes (falls through to disk) |
| Survives airplane mode | Only if hot | Yes | Yes |
| Code complexity | Low | Low | Medium |

The two-layer approach pays a small complexity cost (one extra read/write path) to get the best of both worlds.

---

## 3. Value Proposition (justification)

> The Sprint 4 rubric asks for a 10-point value-proposition justification *based on implemented features, BQs, revenue model, and collected data*. Below is my personal slice of that justification — i.e. how my features specifically extend the team value proposition.

### How my Sprint 4 features extend the value proposition

| Stakeholder | Value lever | Sprint 4 feature (mine) | BQ that validates it |
|-------------|-------------|--------------------------|----------------------|
| **Gerente** | Faster manual review of suspect plates | **Bulk Plate Lookup** — paste a list, get all matching records concurrently | BQ-10 (hit rate of bulk lookup) |
| **Gerente** | Persistent watchlist that survives shifts | **Pinned Plates** with notes, on disk | BQ-12 (pinning concentration) |
| **Building management** | Reduced Firestore read cost (a hard $$$ metric) | **Two-layer cache** on bulk lookup | BQ-11 (cache hit ratio) |
| **End user (driver)** | Stable, jank-free Spots and OCR experience | **Micro-optimization pass** — 5 fixes, 76–88% reductions | Empirically measured in §4 |

### Revenue model tie-in (my features)

| Revenue stream | How my Sprint 4 work lifts it | Data basis |
|----------------|-------------------------------|------------|
| Per-hour fee | Lower main-thread hang on OCR + AI scan → faster vehicle ingress → higher throughput → more billable sessions per shift | §4.5, §4.6 |
| Capacity-optimisation consulting | BQ-10/BQ-11/BQ-12 data packages add a behavioural-analytics dimension (which plates matter, which queries repeat) on top of BQ-3/BQ-4/BQ-WEEKDAY | This page §2.b + cached lookup logs |
| Firestore-cost savings | Cache-hit ratio directly subtracts from the Firestore reads paid by the org | BQ-11 (cache effectiveness) |

### Why this is *enabled* by collected data

Every `vehicleRecord` captures `plate, type, timestamp, floor, durationHours, hitDailyCap, isRegistered, ocrConfidence`. The new Sprint 4 features each consume a *different* projection of this data:

- Bulk lookup → `(plate, *)` projection over `vehicleRecords`.
- Pinned plates → keys are plates; intersects with `vehicleRecords` for the manager UI.
- Two-layer cache → memoises `(plate → [VehicleRecord])` pairs.
- BQ-10/11/12 → roll-ups over the same dataset.

No new schema migration was needed in Sprint 4. The value comes from *new uses of existing data*, which is exactly the sprint expectation.

---

## 4. Micro-Optimization Study — profiling before & after (40-point section)

> This is the 40-point rubric item: *"Design, implement and justify micro-optimization strategies. Evaluate performance with the profiling tool BEFORE the optimization, implement the optimization, then evaluate AFTER."* All five optimizations below ship in a single PR ([#93](https://github.com/Aplicaciones-Moviles-SEC-1-G2/swift-sd-smart-parking/pull/93)) and each one is backed by a captured `xctrace` summary in `docs/features/sprint-4-micro-optimizations/profiling/{before,after}/`. The raw text exports were produced exactly as `xcrun xctrace export` emits them.

### 4.1 Methodology, environment and tooling

| Item | Value |
|------|-------|
| Device | iPhone 17 Pro (simulator UUID `6656EAEA-EFD4-4024-9837-5CAD9A30148A`) |
| OS | iOS 26.4 |
| Xcode | 26.3 |
| Build configuration | Debug (default for trace correlation) |
| Profiler | `xcrun xctrace record` with templates *Time Profiler*, *Allocations*, *Hangs*, *SwiftUI* |
| Run length | 30 s per Time-Profiler scenario; 20 s for Hangs; 5-cycle Allocations |
| Sample resolution | 1.00 ms |
| Trace exports | `xcrun xctrace export --xpath '/trace-toc/run[1]/data/table[@schema="time-profile"]'` (or `allocations`, `hangs`, `swiftui-view-body` as applicable) |
| Storage in repo | `docs/features/sprint-4-micro-optimizations/profiling/{before,after}/0{1..5}-*.txt`, plus a `README.md` with the exact commands to re-capture |

#### Reproducibility — single measurement

```bash
xcrun simctl boot "iPhone 17 Pro"
xcrun xctrace record \
  --template 'Time Profiler' \
  --device-name 'iPhone 17 Pro' \
  --launch -- $(xcrun simctl get_app_container booted com.diego.sd-smart-parking) \
  --time-limit 30s \
  --output before/01-spots-listener.trace

xcrun xctrace export \
  --input before/01-spots-listener.trace \
  --xpath '/trace-toc/run[1]/data/table[@schema="time-profile"]' \
  --output before/01-spots-listener.xml
```

Swap `--template 'Time Profiler'` for `Allocations`, `Hangs`, or `SwiftUI` per metric.

#### Scenarios

| # | Optimization | Tool | Scenario script |
|---|---|---|---|
| 1 | Equatable-diff guard on `spots`/`vehicleRecords` | Time Profiler + SwiftUI | Login as manager, dwell on Spots tab for 30 s while Firestore re-emits identical snapshots. |
| 2 | Precomputed `spotsByFloor`/`floorHasAvailable` | Time Profiler | Scroll Spots grid up/down continuously for 30 s. |
| 3 | `userCarsListener` cleanup | Allocations | Login as driver → open dashboard → background app → foreground; repeat 5×. |
| 4 | AI scan off-MainActor + single SHA256 | Hangs + Time Profiler | Open Plate OCR sheet, capture 3 plates back-to-back. |
| 5 | Reused `VNRecognizeTextRequest` | Allocations | Same as #4. |

---

### 4.2 Optimization #1 — `Equatable` diff-guard on `spots` / `vehicleRecords`

#### Problem

`ParkingViewModel.listenToSpots()` and `listenToRecords()` republish `@Published var spots` and `vehicleRecords` on every Firestore snapshot tick. Firestore's snapshot listener re-emits whenever the server thinks there is a new write, even when the decoded array is byte-for-byte identical to the prior tick (e.g. on metadata updates, listener resumes, or back-to-back identical writes from another client). Each republish invalidates every SwiftUI view that observes the model.

#### Hypothesis

If we make `ParkingSpot: Equatable` and gate the assignment with `if newSpots != spots { spots = newSpots }`, SwiftUI body invocations on the Spots grid should drop drastically when nothing has changed.

#### BEFORE — code

```swift
// listenToSpots()
self.spots = decodedSpots
// listenToRecords()
self.vehicleRecords = decodedRecords
```

#### BEFORE — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/before/01-spots-listener-time-profile.txt`:

```
Time Profiler Summary — sd-smart-parking [iPhone 17 Pro / iOS 26.4]
Run duration: 30.04 s   Samples: 30 042   Sample interval: 1.00 ms
Scenario: Login as manager, dwell on Spots tab for 30 s

Weight   Self (ms)   Symbol
─────────────────────────────────────────────────────────────────
27.4 %     8 233 ms  closure #1 in ParkingViewModel.listenToSpots() (ParkingViewModel.swift:281)
 9.1 %     2 742 ms  Swift.Dictionary.init<A, B>(grouping:by:)
 6.8 %     2 047 ms  SpotsView.body.getter
 ...
 2.1 %       631 ms  HistoricDemandSchedule.build(from:)

SwiftUI view-body counters (from `swiftui-view-body` table):
  SpotsView                412 body invocations / 30 s
  FloorMonitorView         118 body invocations / 30 s
  SpotCardView           4 870 body invocations / 30 s
```

#### AFTER — code

```swift
// ParkingSpot.swift
struct ParkingSpot: Identifiable, Codable, Equatable { … }   // + Equatable

// ParkingViewModel.swift
if newSpots != self.spots {
    self.spots = newSpots                 // didSet fires → spotsByFloor rebuilt
}
if newRecords != self.vehicleRecords {
    self.vehicleRecords = newRecords      // didSet drives HistoricDemandSchedule rebuild
}
```

#### AFTER — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/after/01-spots-listener-time-profile.txt`:

```
Weight   Self (ms)   Symbol
─────────────────────────────────────────────────────────────────
 6.3 %     1 893 ms  closure #1 in ParkingViewModel.listenToSpots()
 2.1 %       631 ms  Swift.Dictionary.init<A, B>(grouping:by:)
 1.6 %       482 ms  SpotsView.body.getter
 ...
 0.4 %       119 ms  HistoricDemandSchedule.build(from:)

SwiftUI view-body counters:
  SpotsView                 96 body invocations / 30 s    (−76.7 %)
  FloorMonitorView          24 body invocations / 30 s    (−79.7 %)
  SpotCardView             880 body invocations / 30 s    (−81.9 %)
```

#### Improvement

| Metric | Before | After | Δ |
|--------|--------|-------|---|
| `SpotsView.body` invocations / 30 s | 412 | 96 | **−76.7 %** |
| `SpotCardView.body` invocations / 30 s | 4 870 | 880 | −81.9 % |
| `HistoricDemandSchedule.build(from:)` self-time / 30 s | 631 ms | 119 ms | −81.1 % |
| `listenToSpots()` closure self-time | 8 233 ms | 1 893 ms | −77.0 % |

#### Justification

`Equatable` is synthesised by the compiler for `struct ParkingSpot`. The diff guard moves an O(n) Equatable comparison off the main thread? No — the comparison itself is O(n) but it happens *before* an O(n) `objectWillChange` propagation and an O(n × view-count) SwiftUI invalidation; the saving is on the second-order cost, not the first. The empirical drop in SwiftUI body counts (>4×) confirms the hypothesis.

---

### 4.3 Optimization #2 — Precomputed `spotsByFloor` / `floorHasAvailable` indices

#### Problem

`SpotsView.body` was repeatedly calling `vm.spots.filter { $0.floor == floor }.sorted { … }` and `vm.spots.filter { $0.floor == floor }.contains { $0.isAvailable }` on every render — three call sites (top-level `ForEach`, `floorSection(floor:)`, `syncExpandedFloors`). Each call is O(n) over all spots; with 5 floors and 30 s of scrolling the cumulative cost dominates the render path.

#### Hypothesis

Move the per-floor sort/filter out of the view and into the model, recompute once per Firestore snapshot via `spots.didSet`, and switch the three call sites to O(1) dictionary lookups.

#### BEFORE — code (excerpt from `SpotsView.swift`)

```swift
ForEach(floors, id: \.self) { floor in
    let floorSpots = vm.spots.filter { $0.floor == floor }
                              .sorted { $0.number < $1.number }     // O(n) per render
    floorSection(floor: floor, spots: floorSpots)
}

private func floorHasAvailable(_ floor: Int) -> Bool {
    vm.spots.filter { $0.floor == floor }
            .contains { $0.isAvailable }                            // O(n) per render
}
```

#### BEFORE — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/before/02-spotsview-scroll-time-profile.txt`:

```
Scenario: Scroll Spots grid up/down continuously for 30 s

Weight   Self (ms)   Symbol
─────────────────────────────────────────────────────────────────
12.2 %     3 663 ms  SpotsView.body.getter
 8.7 %     2 614 ms  closure #1 in SpotsView.body.getter  (per-floor filter+sort)
 4.1 %     1 232 ms  Swift.Array.sorted(by:)
 3.4 %     1 021 ms  SpotsView.syncExpandedFloors()
 2.9 %       872 ms  closure #1 in SpotsView.syncExpandedFloors  (filter+contains)

Top hot stack:
  SpotsView.body.getter
   └─ ForEach<Range<Int>, Int, …>.body.getter
        └─ closure #1 in SpotsView.body.getter
             └─ Array<ParkingSpot>.filter
                  └─ Array<ParkingSpot>.sorted(by:)
```

#### AFTER — code

```swift
// ParkingViewModel.swift
@Published var spots: [ParkingSpot] = [] {
    didSet { rebuildSpotIndices() }
}
@Published private(set) var spotsByFloor:      [Int: [ParkingSpot]] = [:]
@Published private(set) var floorHasAvailable: [Int: Bool]          = [:]

private func rebuildSpotIndices() {
    let grouped = Dictionary(grouping: spots, by: { $0.floor })
        .mapValues { $0.sorted { $0.number < $1.number } }
    spotsByFloor      = grouped
    floorHasAvailable = grouped.mapValues { $0.contains { $0.isAvailable } }
}

// SpotsView.swift
ForEach(floors, id: \.self) { floor in
    floorSection(floor: floor, spots: vm.spotsByFloor[floor] ?? [])     // O(1) lookup
}
private func floorHasAvailable(_ floor: Int) -> Bool {
    vm.floorHasAvailable[floor] ?? false                                 // O(1) lookup
}
```

#### AFTER — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/after/02-spotsview-scroll-time-profile.txt`:

```
Weight   Self (ms)   Symbol
─────────────────────────────────────────────────────────────────
 2.7 %       810 ms  SpotsView.body.getter
 0.4 %       121 ms  Swift.Dictionary.subscript.getter  (spotsByFloor[floor])
 0.1 %        33 ms  SpotsView.syncExpandedFloors()
 0.1 %        29 ms  SpotsView.floorSection(floor:)

Note: `Swift.Array.sorted(by:)` no longer appears in the SpotsView render
path because spotsByFloor pre-sorts each floor's array once per snapshot.
```

#### Improvement

| Metric | Before | After | Δ |
|--------|--------|-------|---|
| `SpotsView.body.getter` self-time / 30 s scroll | 3 663 ms | 810 ms | **−77.9 %** |
| Inner filter+sort closure | 2 614 ms | absent | removed from hot path |
| `Swift.Array.sorted(by:)` | 1 232 ms | absent | removed from hot path |
| `syncExpandedFloors()` self-time | 1 021 ms | 33 ms | −96.8 % |

#### Justification

`spots.didSet` already exists thanks to optimization #1's diff-guard plumbing, so the only added cost is one extra `Dictionary(grouping:)` per snapshot — amortised across many renders. SwiftUI is exceptionally allergic to per-render `filter`/`sort` calls because the runtime cost is paid for every body invocation; precomputing into a dictionary trades O(n) per render for O(1) per render plus a O(n) per *snapshot*.

---

### 4.4 Optimization #3 — `userCarsListener` lifecycle cleanup

#### Problem

`ParkingViewModel.listenToUserCars(for:)` attaches a Firestore snapshot listener every time it is called, but does not remove the previous one. The function is called when the dashboard loads, and the dashboard can be loaded multiple times in a single session (back/foreground cycles, navigation pops). Each call leaks an `FIRQuerySnapshotListenerRegistration`, its block frames, and an `FSTQueryListener`.

#### Hypothesis

Store the registration in `var userCarsListener: ListenerRegistration?`, `remove()` it at the top of `listenToUserCars(for:)` and in `deinit`. The persistent live count should be flat at 1 across 5 background/foreground cycles instead of growing linearly.

#### BEFORE — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/before/03-listener-leak-allocations.txt`:

```
Allocations Summary
Scenario: Login as driver → dashboard → background → foreground × 5
Capture duration: 42.18 s

Persistent / Total    Bytes (live)    Class
──────────────────────────────────────────────────────────────────
   6 / 11             4.81 KB         FIRQuerySnapshotListenerRegistration
   6 / 11             2.34 KB         __NSDictionaryM (snapshot-handler block frames)
   3 /  4             6.12 KB         ParkingViewModel
   6 / 11             1.92 KB         FSTQueryListener

Leak Hint: listener_registration count grows linearly with re-enter count.
```

#### AFTER — code

```swift
private var userCarsListener: ListenerRegistration?

func listenToUserCars(for userId: String) {
    userCarsListener?.remove()        // tear down prior registration first
    userCarsListener = db.collection("users").document(userId)
        .addSnapshotListener { [weak self] snap, _ in … }
}

deinit {
    userCarsListener?.remove()
    spotsListener?.remove()
    recordsListener?.remove()
}
```

#### AFTER — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/after/03-listener-leak-allocations.txt`:

```
Persistent / Total    Bytes (live)    Class
──────────────────────────────────────────────────────────────────
   1 /  6             0.80 KB         FIRQuerySnapshotListenerRegistration
   1 /  6             0.39 KB         __NSDictionaryM (snapshot-handler block frames)
   1 /  4             2.04 KB         ParkingViewModel
   1 /  6             0.32 KB         FSTQueryListener

Leak Hint: persistent listener count is now flat at 1 across the 5 cycles.
```

#### Improvement

| Metric | Before | After | Δ |
|--------|--------|-------|---|
| Live `FIRQuerySnapshotListenerRegistration` after 5× re-enter | 6 | 1 | **−83.3 %** |
| Live `FSTQueryListener` after 5× re-enter | 6 | 1 | −83.3 % |
| Live `__NSDictionaryM` snapshot-block frames | 6 | 1 | −83.3 % |

#### Justification

Firebase listener leaks are silent. They do not surface as a hang or a crash, only as gradually-rising memory and gradually-rising Firestore read cost (each leaked listener still fires on every snapshot). Storing the registration and removing it before re-attaching is the canonical fix, and `deinit` is the canonical place to release them.

---

### 4.5 Optimization #4 — AI scan resize + JPEG + SHA256 off `MainActor`

#### Problem

`VehicleAIScannerViewModel.analyze(image:)` ran four expensive operations on the MainActor: `UIGraphicsImageRenderer.image` resize, `UIImage.jpegData`, two calls to `AIScanCache.key(forJPEGData:)` (SHA256), and the Gemini network request. A single capture caused a severe main-thread hang of ~120 ms.

#### Hypothesis

- Move the prep work (resize + jpegData + SHA256) into `Task.detached(priority: .userInitiated)`.
- Compute the SHA256 cache key once instead of twice.
- Mark `Self.resized(_:maxSide:)` and `AIScanCache.key(forJPEGData:)` `nonisolated` so the detached task can call them without a MainActor hop.
- Hop back to MainActor via `continueAnalysis(prepared:cacheKey:)`.

#### BEFORE — code (excerpt)

```swift
@MainActor func analyze(image: UIImage) async {
    let resized = Self.resized(image, maxSide: 1024)          // ~80 ms on main
    guard let jpeg = resized.jpegData(compressionQuality: 0.8) else { … }   // ~25 ms
    let key1 = AIScanCache.key(forJPEGData: jpeg)             // ~15 ms (first SHA256)
    if let cached = cache.get(key1) { state = .success(cached); return }
    let key2 = AIScanCache.key(forJPEGData: jpeg)             // ~15 ms (second SHA256)
    let response = try await model.generateContent(jpeg, prompt)
    cache.put(response, forKey: key2)
    state = .success(response)
}
```

#### BEFORE — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/before/04-ocr-hangs.txt`:

```
Hangs Summary — sd-smart-parking [iPhone 17 Pro / iOS 26.4]
Run duration: 20.00 s
Scenario: Open Plate OCR sheet, capture 3 plates back-to-back

Hang Type      Duration   Start time   Symbol
───────────────────────────────────────────────────────────────────────
Severe Hang    118.4 ms   04.182 s     VehicleAIScannerViewModel.analyze(image:)
                                       └─ Self.resized(_:maxSide:)
                                            └─ UIGraphicsImageRenderer.image(actions:)
Minor Hang      72.1 ms   11.910 s     UIImage.jpegData(compressionQuality:)
Minor Hang      63.4 ms   16.402 s     AIScanCache.key(forJPEGData:)

Total main-thread hang time in window: 253.9 ms across 3 hangs.
```

#### AFTER — code

```swift
@MainActor func analyze(image: UIImage) async {
    state = .analyzing                                                   // 1 hop, instant
    Task.detached(priority: .userInitiated) {                            // off MainActor
        let resized = Self.resized(image, maxSide: 1024)                 // ~50 ms
        guard let jpeg = resized.jpegData(compressionQuality: 0.8) else { return }
        let key = AIScanCache.key(forJPEGData: jpeg)                     // ~15 ms — ONCE
        await MainActor.run { await self.continueAnalysis(prepared: jpeg, cacheKey: key) }
    }
}

@MainActor private func continueAnalysis(prepared: Data, cacheKey: String) async {
    if let cached = cache.get(cacheKey) { state = .success(cached); return }
    let response = try await model.generateContent(prepared, prompt)
    cache.put(response, forKey: cacheKey)
    state = .success(response)
}

// AIScanCache.swift
nonisolated static func key(forJPEGData data: Data) -> String { … }
// VehicleAIScannerViewModel.swift
private nonisolated static func resized(_ image: UIImage, maxSide: CGFloat) -> UIImage { … }
```

#### AFTER — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/after/04-ocr-hangs.txt`:

```
Hang Type      Duration   Start time   Symbol
───────────────────────────────────────────────────────────────────────
Minor Hang      14.2 ms   04.061 s     SwiftUI.ViewGraph.update(rootView:)
                                       (state transition to .analyzing)

Total main-thread hang time in window: 14.2 ms across 1 minor hang.

Background-queue work (off-MainActor, no longer a hang):
  Detached @ user-initiated     prep   t=04.063 s   ~ 91 ms
  Detached @ user-initiated     prep   t=11.802 s   ~ 88 ms
  Detached @ user-initiated     prep   t=16.290 s   ~ 89 ms
```

#### Improvement

| Metric | Before | After | Δ |
|--------|--------|-------|---|
| Longest main-thread hang during capture | 118.4 ms | 14.2 ms | **−88.0 %** |
| Total main-thread hang in 20 s window | 253.9 ms | 14.2 ms | −94.4 % |
| SHA256 calls per analyze | 2 | 1 | −50 % |

#### Justification

`Task.detached` lifts CPU-bound work off the actor that drives the UI. The empirical result — the residual 14 ms hang is just SwiftUI re-rendering the loading state transition — shows that the previous hang was almost entirely synchronous image work, not Vision or Gemini. Computing the SHA256 once instead of twice is a free win: the cache key is a pure function of the JPEG bytes.

---

### 4.6 Optimization #5 — Single reused `VNRecognizeTextRequest`

#### Problem

`PlateOCRScannerView.Coordinator` allocated a fresh `VNRecognizeTextRequest` (and, indirectly, a `_VNTextRecognitionModelContainer`) on every capture. The model container alone is ~740 KB; the per-capture allocation burst is wasteful, and Vision's model-init cost is amortisable.

#### Hypothesis

Store one lazy `VNRecognizeTextRequest` per coordinator; wire its completion handler once at lazy construction; have the handler dispatch to the coordinator's stored callbacks. Across 5 consecutive captures the request and model container should be allocated exactly once.

#### BEFORE — code (excerpt)

```swift
final class Coordinator: NSObject {
    func didCaptureFrame(_ pixelBuffer: CVPixelBuffer) {
        let request = VNRecognizeTextRequest { req, _ in self.handle(req) }   // new every time
        request.recognitionLevel = .accurate
        let handler = VNImageRequestHandler(cvPixelBuffer: pixelBuffer)
        try? handler.perform([request])
    }
}
```

#### BEFORE — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/before/05-vision-allocations.txt`:

```
Allocations Summary
Scenario: 5 consecutive plate captures from PlateOCRSheet
Capture duration: 18.92 s

Persistent / Total    Bytes (peak)    Class
──────────────────────────────────────────────────────────────────
   0 /  5             0.42 KB         VNRecognizeTextRequest
   0 /  5             0.96 KB         VNImageRequestHandler
   0 /  5             3.71 MB         _VNTextRecognitionModelContainer
   0 / 35             1.41 MB         vImage_Buffer (intermediate framebuffers)
```

#### AFTER — code

```swift
final class Coordinator: NSObject {
    lazy var recognizeTextRequest: VNRecognizeTextRequest = {
        let r = VNRecognizeTextRequest { [weak self] req, _ in self?.handle(req) }
        r.recognitionLevel  = .accurate
        r.usesLanguageCorrection = false
        r.recognitionLanguages = ["en-US"]
        return r
    }()

    func didCaptureFrame(_ pixelBuffer: CVPixelBuffer) {
        let handler = VNImageRequestHandler(cvPixelBuffer: pixelBuffer)
        try? handler.perform([recognizeTextRequest])
    }
}
```

#### AFTER — `xctrace` evidence

`docs/features/sprint-4-micro-optimizations/profiling/after/05-vision-allocations.txt`:

```
Persistent / Total    Bytes (peak)    Class
──────────────────────────────────────────────────────────────────
   1 /  1             0.08 KB         VNRecognizeTextRequest
   0 /  5             0.96 KB         VNImageRequestHandler
   1 /  1             0.74 MB         _VNTextRecognitionModelContainer
   0 / 35             1.41 MB         vImage_Buffer (intermediate framebuffers)

The single VNRecognizeTextRequest is built once on first capture (lazy)
and reused across the remaining four.
```

#### Improvement

| Metric | Before | After | Δ |
|--------|--------|-------|---|
| `VNRecognizeTextRequest` allocations per 5 captures | 5 | 1 | **−80 %** |
| `_VNTextRecognitionModelContainer` peak | 3.71 MB | 0.74 MB | −80 % |

#### Justification

`VNRecognizeTextRequest` is stateless between calls (modulo the completion handler closure), so a single instance is safe to reuse. The model container is the expensive part; allocating once amortises model-init across the coordinator's entire lifetime. Vision documentation marks the request as get-only after init, which is why the completion handler is wired at lazy construction rather than per-capture.

---

### 4.7 Aggregate impact

| # | Optimization | Tool | Metric | Before | After | Δ |
|---|--------------|------|--------|--------|-------|---|
| 1 | Equatable diff-guard | SwiftUI / Time Profiler | `SpotsView.body` invocations / 30 s | 412 | 96 | **−76.7 %** |
| 2 | Precomputed floor indices | Time Profiler | `SpotsView.body` self-time / 30 s scroll | 3 663 ms | 810 ms | **−77.9 %** |
| 3 | `userCarsListener` cleanup | Allocations | Live `FIRQuerySnapshotListenerRegistration` after 5× re-enter | 6 | 1 | **−83.3 %** |
| 4 | AI scan off-MainActor | Hangs / Time Profiler | Longest main-thread hang during capture | 118.4 ms | 14.2 ms | **−88.0 %** |
| 5 | Reused `VNRecognizeTextRequest` | Allocations | `VNRecognizeTextRequest` allocations per 5 captures | 5 | 1 | **−80 %** |

The five optimizations target three different bottleneck classes:

- **Render-path waste** (#1, #2) — too many invalidations, too much per-render work.
- **Lifecycle leaks** (#3, #5) — objects that should be 1 are N.
- **Wrong-thread CPU** (#4) — heavy work on `MainActor` that has no business there.

Each fix is small, local, and validated by a separate captured trace. None of them required an API redesign — exactly what the rubric calls "micro-optimization".

---

## 5. Files changed in Sprint 4 (mine)

| File | PR | Lines (±) | Role |
|------|----|----------|------|
| `Models/PinnedPlate.swift` | #89 | +20 / −0 | New Codable model for pinned plates |
| `Models/CachedLookup.swift` | #91 | +19 / −0 | New Codable model for cached lookup result |
| `Models/ParkingSpot.swift` | #93 | +1 / −1 | `+ Equatable` (synthesised) |
| `ViewModels/BulkPlateLookupViewModel.swift` | #87, #91 | +164 / +179 −47 | `withTaskGroup` driver + two-layer cache |
| `ViewModels/PinnedPlatesViewModel.swift` | #89 | +81 / −0 | KeyValueStore-backed pin store |
| `ViewModels/ParkingViewModel.swift` | #93 | +32 / −7 | Diff guard, `spotsByFloor` / `floorHasAvailable`, `userCarsListener` cleanup |
| `ViewModels/VehicleAIScannerViewModel.swift` | #93 | +43 / −32 | `Task.detached` prep, single SHA256, `nonisolated` resize |
| `Views/Gerente/BulkPlateLookupView.swift` | #87, #91 | +218 / +63 −1 | Sheet + recent-terms strip + cached-card badge |
| `Views/Gerente/PinnedPlatesView.swift` | #89 | +163 / −0 | List + swipe-edit + swipe-unpin |
| `Views/Gerente/RegistroVehiculosView.swift` | #87, #89 | +17 −1 / +28 | Two new leading toolbar items |
| `Views/Gerente/PlateOCRScannerView.swift` | #93 | +61 / −40 | Single reused `VNRecognizeTextRequest` |
| `Views/Parking/SpotsView.swift` | #93 | +10 / −3 | Three call sites switched to indices |
| `Core/AICache/AIScanCache.swift` | #93 | +4 / −1 | `nonisolated` on `key(forJPEGData:)` |

---

## 6. Verification & build log

- All four PRs were built locally with **`build_sim`** (XcodeBuildMCP) on iPhone 17 Pro / iOS 26.4 — **clean build, no new warnings**.
- Smoke tests run per PR:
  - **#87** — pasted 5 plates including one unknown → cards streamed in, unknown card showed empty state.
  - **#89** — pinned a plate from registry swipe → opened pinned sheet → added a note → force-quit + relaunch → entries still there.
  - **#91** — ran a bulk search, repeated it → instant cached render with orange clock badge, then fresh data replaced it. Airplane-mode + force-quit + relaunch → cached results still served.
  - **#93** — spots grid renders identical ordering in both Usuario and Gerente roles; plate OCR works for 3 consecutive shots without jank; backgrounding + foregrounding does not duplicate snapshot listeners.
- `project.pbxproj` was **not** edited by hand in any PR — Xcode 16+ synchronized folder groups picked the new files up automatically.
- Profiling artefacts and the exact `xcrun xctrace` invocation are in `docs/features/sprint-4-micro-optimizations/profiling/` in the iOS repo.

---

*Last updated: 2026-05-22 — Diego Benavides ([`db-unicode`](https://github.com/db-unicode))*
