# Vivavoce 2 — Diego Benavides — Oral Exam Reference

> SD Smart Parking — Universidad de los Andes, ISIS-3510

---

## Table of Contents

1. [Best Floor Recommendation (Type 2 Analytics)](#1-best-floor-recommendation--type-2-analytics)
2. [Sign In with Microsoft (Authentication)](#2-sign-in-with-microsoft--authentication)
3. [Time-Aware Parking Status (Context-Aware)](#3-time-aware-parking-status--context-aware)
4. [Smart License Plate OCR (Smart Feature)](#4-smart-license-plate-ocr--smart-feature)
5. [Calendar Export & Trip Planner (External Services)](#5-calendar-export--trip-planner--external-services)

---

## 1. Best Floor Recommendation — Type 2 Analytics

**Commit:** `a2bdea1`

| | |
|---|---|
| **Feature type** | Type 2 Analytics |
| **Architectural pattern** | MVVM (whole app) |
| **Design pattern** | None beyond MVVM |
| **One-sentence defense** | "I added computed properties to ParkingViewModel that analyze per-floor availability in real time and surface a best-floor recommendation with tie suppression." |

### 1.1 Live demo script

**Setup:** Logged in as Usuario (driver). At least 3 floors with varying availability in Firestore. One floor should clearly have the most spots (e.g., Floor 1: 10 available, Floor 2: 3 available).

**Demo steps:**
1. Open the app. Navigate to the **Spots** tab.
2. **Point at the green banner** at the top: "Best floor: Floor 1 — 10 spots available."
3. **Point at the FloorBadge** next to Floor 1's header: "Recommended" in green.
4. **Say:** "The recommendation comes from a computed property on ParkingViewModel that sorts floors by availability and suppresses the recommendation if the top two are within 2 spots."
5. If possible, modify Firestore to create a tie (e.g., set Floor 2 to 9 spots). The banner disappears.
6. **Say:** "The tie-suppression heuristic prevents misleading recommendations."

**If something fails live:** Open `ParkingViewModelTests.swift` and show the 12 tests that cover all edge cases.

### 1.2 How it was implemented

I added two computed properties to `ParkingViewModel`: `floorAvailability` groups spots by floor and counts available/total, and `recommendedFloor` picks the floor with the most spots while suppressing ties within 2. `SpotsView` reads `recommendedFloor` and shows a banner + `FloorBadge` component. Twelve tests cover all edge cases including ties, empty data, and urgency thresholds.

### 1.3 Design pattern

**Pattern:** None beyond MVVM

**Where:** The feature lives in `ParkingViewModel.swift:36-64` (ViewModel) and `SpotsView.swift` + `FloorBadge.swift` (View).

**One-sentence why:** The feature is two computed properties and a badge — MVVM handles this cleanly without a separate pattern.

**One-sentence how it's implemented (not just used):** I wrote the floor-grouping and tie-suppression algorithms as computed properties, separating the business logic from the view rendering.

**If asked 'isn't this just SwiftUI doing the work for you?':**
> "SwiftUI re-renders when `spots` changes, but the recommendation algorithm — grouping, sorting, tie suppression — is logic I wrote in the ViewModel. SwiftUI doesn't know what a 'best floor' is."

### 1.4 Architectural pattern: MVVM

| Layer | File |
|---|---|
| Model | `sd-smart-parking/Models/ParkingSpot.swift` |
| ViewModel | `sd-smart-parking/ViewModels/ParkingViewModel.swift` |
| View | `sd-smart-parking/Views/Parking/SpotsView.swift`, `sd-smart-parking/Views/Components/FloorBadge.swift` |

**One-sentence MVVM defense:** "We separate state and business logic in the ViewModel from rendering in the View, with plain data Models — SwiftUI gives us the reactivity, but the layer separation is our own discipline."

### 1.5 Key code

#### `sd-smart-parking/ViewModels/ParkingViewModel.swift:45-64`
```swift
var recommendedFloor: Int? {
    let avail = floorAvailability
    guard !avail.isEmpty else { return nil }
    let sorted = avail.sorted { $0.value.available > $1.value.available }
    let best = sorted[0]
    guard best.value.available > 0 else { return nil }
    if sorted.count >= 2 {
        let second = sorted[1]
        if best.value.available - second.value.available <= 2 {
            return nil
        }
    }
    return best.key
}
```
**This is the recommendation algorithm. It sorts floors by available spots and suppresses the result if the top two are within 2 spots of each other — the tie-suppression heuristic.**

#### `sd-smart-parking/Views/Components/FloorBadge.swift:8-19`
```swift
struct FloorBadge: View {
    let isUrgent: Bool
    var body: some View {
        Text(isUrgent ? "Last spots!" : "Recommended")
            .font(.system(size: 12, weight: .semibold))
            .foregroundColor(isUrgent ? .orange : .green)
            .background((isUrgent ? Color.orange : Color.green).opacity(0.1))
            .clipShape(Capsule())
    }
}
```
**Urgency threshold: <=4 spots shows orange "Last spots!", otherwise green "Recommended".**

### 1.6 Likely questions and answers

**Q: Why no design pattern beyond MVVM?**
A: The feature is two computed properties and a small view component. Introducing a pattern (e.g., Repository, Strategy) would be over-engineering. MVVM handles this cleanly.

**Q: Show me where the business logic lives.**
A: Open `ParkingViewModel.swift:45`. Point at `recommendedFloor`. All the logic — sorting, tie suppression — is here, not in the View.

**Q: What did SwiftUI give you for free, and what did you write?**
A: SwiftUI gives `@Published` reactivity so the view updates when `spots` changes. I wrote: the grouping algorithm (`floorAvailability`), the recommendation with tie suppression (`recommendedFloor`), and the `FloorBadge` component.

**Q: How did you test this?**
A: 12 tests using Swift Testing. Tests inject `ParkingSpot` arrays directly into the ViewModel's `spots` property and verify `recommendedFloor` and `floorAvailability`. Edge cases: clear winner, tie within threshold, tie exactly at threshold, all full, all equal, single floor, empty.

**Q: What happens when all floors are full?**
A: `recommendedFloor` returns `nil` because `best.value.available > 0` guard fails. The banner doesn't render.

**Q: Why a threshold of 2 for tie suppression?**
A: It's a heuristic. Within 2 spots, the recommendation could flip frequently as spots are taken/freed. Suppressing avoids misleading the driver. The threshold is hardcoded — with more time I'd make it configurable.

**Q: What would you change with more time?**
A: Make the tie threshold configurable via Firestore. Add floor proximity or user preference to the ranking. Animate the banner appearance.

### 1.7 Evidence it runs

- **Build:** clean
- **Tests:** 12 passing (Swift Testing)
- **Manually verified:** banner shows/hides correctly, badge renders, real-time updates work

### 1.8 Known weaknesses

- No design pattern beyond MVVM — be ready to defend why that's appropriate for this scope
- Tie threshold (2) is hardcoded
- Recommendation is purely availability-based — no floor proximity or preference factoring

---

## 2. Sign In with Microsoft — Authentication

**Commit:** `3ca3ce4`

| | |
|---|---|
| **Feature type** | Authentication |
| **Architectural pattern** | MVVM (whole app) |
| **Design pattern** | Strategy |
| **One-sentence defense** | "I added Microsoft as an OAuth provider by extracting the provider call behind a protocol, enabling mock-based testing of the auth flow." |

### 2.1 Live demo script

**Setup:** App installed on simulator, Microsoft provider enabled in Firebase console, user not logged in.

**Demo steps:**
1. Open the app. See the Login screen.
2. Scroll down to the **"Continue with Microsoft"** button.
3. Tap it. The Microsoft OAuth consent screen appears.
4. **Point at the screen and say:** "This is Firebase's OAuthProvider presenting Microsoft's login."
5. Complete the sign-in with a Microsoft account (or cancel to show the error path).
6. **Say:** "After signing in, Firebase's auth state listener fires and routes me to the dashboard -- same mechanism as Google sign-in."

**If something fails live:** Show the error message in the UI. Then show the test file to prove the error path is tested.

### 2.2 How it was implemented

I defined a `MicrosoftOAuthProviding` protocol with a single `signIn()` method, implemented it in `FirebaseMicrosoftOAuth` using Firebase's `OAuthProvider`, and injected it into `AuthViewModel` via constructor injection. The ViewModel's `signInWithMicrosoft()` delegates to the injected strategy and manages loading/error state. Tests inject a `MockMicrosoftOAuth` to verify both the success and error paths without hitting Firebase.

### 2.3 Design pattern: Strategy

**Where:** `sd-smart-parking/ViewModels/AuthViewModel.swift:16-26`

**One-sentence why:** Extracting the Microsoft OAuth call behind a protocol lets us test the ViewModel without a real Firebase connection.

**One-sentence how it's implemented (not just used):** I defined the `MicrosoftOAuthProviding` protocol, wrote `FirebaseMicrosoftOAuth` as the production conformance and `MockMicrosoftOAuth` as the test conformance, and wired them through constructor injection with a default parameter.

**If asked 'isn't this just SwiftUI doing the work for you?':**
> "SwiftUI handles the reactivity between the ViewModel and the View. The Strategy pattern lives entirely in the ViewModel layer -- the protocol, the two implementations, and the injection point are all code I wrote. SwiftUI is not involved in that separation."

### 2.4 Architectural pattern: MVVM

| Layer | File |
|---|---|
| Model | `sd-smart-parking/Models/User.swift` |
| ViewModel | `sd-smart-parking/ViewModels/AuthViewModel.swift` |
| View | `sd-smart-parking/Views/Login/LoginView.swift` |

**One-sentence MVVM defense:** "We separate state and business logic in the ViewModel from rendering in the View, with plain data Models -- SwiftUI gives us the reactivity, but the layer separation is our own discipline."

### 2.5 Key code

#### `sd-smart-parking/ViewModels/AuthViewModel.swift:16-26`
```swift
protocol MicrosoftOAuthProviding {
    func signIn() async throws
}

struct FirebaseMicrosoftOAuth: MicrosoftOAuthProviding {
    func signIn() async throws {
        let provider = OAuthProvider(providerID: "microsoft.com")
        let credential = try await provider.credential(with: nil)
        try await Auth.auth().signIn(with: credential)
    }
}
```
**The protocol is the strategy interface. FirebaseMicrosoftOAuth is the production strategy. In tests, MockMicrosoftOAuth replaces it via constructor injection.**

#### `sd-smart-parking/ViewModels/AuthViewModel.swift:50-54`
```swift
private let microsoftOAuth: MicrosoftOAuthProviding

init(microsoftOAuth: MicrosoftOAuthProviding = FirebaseMicrosoftOAuth()) {
    self.microsoftOAuth = microsoftOAuth
```
**Constructor injection with a default. Production code doesn't change; tests pass a mock.**

### 2.6 Likely questions and answers

**Q: Why Strategy instead of just adding another method like signInWithGoogle?**
A: signInWithGoogle calls Firebase directly inside the ViewModel and can't be unit-tested in isolation. Strategy lets me inject a mock and test error/success paths. I only applied it to Microsoft because it was the new addition -- retrofitting the others wasn't in scope.

**Q: Show me where the pattern is implemented.**
A: Open `AuthViewModel.swift:16`. Point at `MicrosoftOAuthProviding`. Then line 20 for `FirebaseMicrosoftOAuth`. Then line 53 for the injection. Three pieces: interface, implementation, injection.

**Q: What did SwiftUI give you for free, and what did you write?**
A: SwiftUI gives `@Published` and `ObservableObject` for reactivity. I wrote the protocol, both conforming types, the injection, the async method with error handling, and the 3 tests.

**Q: How did you test this?**
A: 3 tests using Swift Testing. A `MockMicrosoftOAuth` records whether `signIn()` was called and can optionally throw. Tests verify: error sets `errorMessage` and clears `isLoading`; success calls the provider; success without real Firebase doesn't set `isLoggedIn` (proving it relies on the auth state listener).

**Q: What happens if the user cancels the Microsoft login?**
A: Firebase throws an error, the catch block sets `errorMessage` to "Microsoft Sign-In was cancelled or failed." and resets `isLoading`. The UI shows the error inline.

**Q: Why not use the same protocol for all providers?**
A: Good idea for future work. Right now only Microsoft has it because it was the new addition. The others work fine but aren't testable in isolation -- that's a known weakness.

**Q: What would you change with more time?**
A: Extract Google and biometric sign-in behind similar protocols so all providers are testable. Also, differentiate user-cancelled vs. network-error in the error message.

### 2.7 Evidence it runs

- **Build:** clean
- **Tests:** 3 passing (Swift Testing)
- **Manually verified:** button renders, OAuth flow opens, cancel shows error, success routes to dashboard

### 2.8 Known weaknesses

- Only Microsoft uses the Strategy pattern -- Google and biometric sign-in call Firebase directly without a protocol boundary
- Error message is generic and doesn't distinguish cancellation from failure
- No offline handling for the OAuth flow

---

## 3. Time-Aware Parking Status — Context-Aware

**Commit:** `3c1eb4b`

| | |
|---|---|
| **Feature type** | Context-Aware |
| **Architectural pattern** | MVVM (whole app) |
| **Design pattern** | None beyond MVVM |
| **One-sentence defense** | "I built a time-aware dashboard that adapts to demand level (peak/valley/normal), operating status (open/closing-soon/closed), and day of week — all computed from the current time without user input." |

### 3.1 Live demo script

**Setup:** Logged in as Usuario. Know the current time relative to the parking schedule (weekday: peak 6-9, valley 12-15; closing at 22:00).

**Demo steps:**
1. Open the dashboard.
2. **Point at the colored banner** at the top. Say what demand level it shows and why (e.g., "It's 2 PM on a Thursday, so we're in valley hours — the green leaf banner").
3. **Point at the countdown text** below the label (e.g., "1h 0m para horario normal").
4. **Say:** "This comes from `PeakHoursSchedule.demandLevel(at:)` — a pure function that takes a Date and returns peak, valley, or normal based on the day of week and hour."
5. If you can wait until the minute changes (or change the simulator clock), show the countdown update.
6. **Say:** "The dashboard uses `TimelineView(.periodic(from: Date(), by: 60))` to refresh every 60 seconds."

**If something fails live:** Open `ParkingTimeStatusTests.swift` — 35 tests that cover every boundary.

### 3.2 How it was implemented

I created `PeakHoursSchedule` in the Model layer with static methods that compute demand level, operating status, and transition countdowns from a `Date`. The dashboard wraps its content in a `TimelineView` that fires every 60 seconds, recalculating all three values and rendering the appropriate banner or closed card. Three new view components handle the visual states: `ParkingStatusBannerView`, `ClosingSoonBannerView`, and `ParkingClosedCardView`.

### 3.3 Design pattern

**Pattern:** None beyond MVVM

**Where:** Model logic in `ParkingTimeStatus.swift`, Views in `ParkingStatusBannerView.swift` and `ParkingClosedCardView.swift`.

**One-sentence why:** The feature is a stateless computation (Date -> UI state) plus three view components — MVVM handles this without a separate pattern.

**One-sentence how it's implemented (not just used):** I wrote `PeakHoursSchedule` as a pure static type with four methods that convert a Date into demand level, operating status, and countdown text — the View just renders the result.

**If asked 'isn't this just SwiftUI doing the work for you?':**
> "SwiftUI gives me `TimelineView` to refresh periodically. But the scheduling logic — which hour ranges are peak, how to compute countdowns, weekday vs. weekend — is all in `PeakHoursSchedule`, which I wrote. SwiftUI has no concept of parking demand levels."

### 3.4 Architectural pattern: MVVM

| Layer | File |
|---|---|
| Model | `sd-smart-parking/Models/ParkingTimeStatus.swift` |
| ViewModel | `sd-smart-parking/ViewModels/ParkingViewModel.swift` (existing, provides config) |
| View | `DashboardView.swift`, `ParkingStatusBannerView.swift`, `ParkingClosedCardView.swift` |

**One-sentence MVVM defense:** "We separate state and business logic in the ViewModel from rendering in the View, with plain data Models — SwiftUI gives us the reactivity, but the layer separation is our own discipline."

### 3.5 Key code

#### `sd-smart-parking/Models/ParkingTimeStatus.swift:41-58`
```swift
static func demandLevel(at date: Date) -> DemandLevel {
    let calendar = Calendar.current
    let hour = calendar.component(.hour, from: date)
    let weekend = isWeekend(at: date)
    let peaks = weekend ? weekendPeakRanges : weekdayPeakRanges
    let valleys = weekend ? weekendValleyRanges : weekdayValleyRanges
    for range in peaks {
        if hour >= range.start && hour < range.end { return .peak }
    }
    for range in valleys {
        if hour >= range.start && hour < range.end { return .valley }
    }
    return .normal
}
```
**Pure function: Date in, DemandLevel out. Weekday has peak 6-9 and valley 12-15. Weekend has no peaks, valley 6-22. Everything else is normal.**

#### `sd-smart-parking/Models/ParkingTimeStatus.swift:75-91`
```swift
static func operatingStatus(at date: Date, openingHour: Int, closingHour: Int) -> ParkingOperatingStatus {
    let components = Calendar.current.dateComponents([.hour, .minute], from: date)
    let hour = components.hour ?? 0
    let minute = components.minute ?? 0
    if hour < openingHour || hour >= closingHour {
        return .closed(opensAt: openingHour)
    }
    let minutesUntilClosing = (closingHour - hour) * 60 - minute
    if minutesUntilClosing <= 30 {
        return .closingSoon(minutesLeft: minutesUntilClosing)
    }
    return .open
}
```
**Three states: closed, closingSoon (<=30 min), open. Opening/closing hours are configurable from ParkingConfig.**

### 3.6 Likely questions and answers

**Q: Why no design pattern beyond MVVM?**
A: The feature is a stateless computation (Date -> enums) plus view rendering. There's no varying behavior to abstract behind a protocol — the schedule is static data, not a swappable strategy. MVVM is the right level of separation here.

**Q: Show me where the context awareness happens.**
A: Open `ParkingTimeStatus.swift:41`. `demandLevel(at:)` takes the current date and classifies the hour. Then open DashboardView — `TimelineView` calls this every 60 seconds. The UI adapts without any user action.

**Q: What did SwiftUI give you for free, and what did you write?**
A: SwiftUI gives `TimelineView` for the 60-second refresh. I wrote: `PeakHoursSchedule` with all scheduling logic (4 methods), `DemandLevel` and `ParkingOperatingStatus` enums, `ParkingStatusBannerView`, `ClosingSoonBannerView`, `ParkingClosedCardView`, and 35 tests.

**Q: How did you test this?**
A: 35 tests in `ParkingTimeStatusTests.swift`. Tests construct specific dates (e.g., Thursday at 7:30 AM, Saturday at 10 AM) and verify the output of `demandLevel`, `operatingStatus`, and `transitionCountdown`. Boundary cases covered: peak start/end, valley start/end, closing-soon edge at 30 min, weekend vs. weekday.

**Q: What happens if the schedule changes?**
A: Currently the schedule is hardcoded. There's a TODO to move it to Firestore. If it changed, we'd need to refetch — but today it's static.

**Q: What would you change with more time?**
A: Move the schedule to Firestore so it's configurable without a code update. Add a push notification for closing-soon. Track demand history for analytics.

### 3.7 Evidence it runs

- **Build:** clean
- **Tests:** 35 passing (Swift Testing)
- **Manually verified:** banners change by hour, closed card shows after closing, weekend shows valley

### 3.8 Known weaknesses

- Schedule is hardcoded — TODO to move to Firestore
- No design pattern beyond MVVM — defend MVVM thoroughly if asked
- Closing-soon threshold (30 min) is not configurable

---

## 4. Smart License Plate OCR — Smart Feature

**Commit:** `8b2bbff`

| | |
|---|---|
| **Feature type** | Smart Feature |
| **Architectural pattern** | MVVM (whole app) |
| **Design pattern** | Strategy |
| **One-sentence defense** | "I built a license plate scanner that uses Apple Vision's neural OCR to extract text from camera photos, then validates candidates against the Colombian plate format via a Strategy protocol." |

### 4.1 Live demo script

**Setup:** Logged in as Gerente. Have a Colombian license plate image ready (printed or on another device). Camera permissions granted.

**Demo steps:**
1. Navigate to **Create Record**.
2. Tap **"Scan Plate"**. A camera sheet opens.
3. Point the camera at the license plate. Tap **"Capture"**.
4. **Point at the screen and say:** "Vision's `VNRecognizeTextRequest` runs on-device OCR on the captured photo."
5. The recognized plate appears in large monospaced text (e.g., "ABC123").
6. Tap **"Use Plate"**. The plate and confidence auto-fill in the form.
7. **Say:** "The validation uses a Strategy pattern — `ColombianPlateStrategy` strips separators and matches `^[A-Z]{3}[0-9]{3}$`."

**If something fails live:** Show the error state ("No valid license plate found"). Then show `ColombianPlateValidatorTests.swift` — 18 tests that prove the validation works with various separator characters.

### 4.2 How it was implemented

I created a `PlateValidationStrategy` protocol with one method and a `ColombianPlateStrategy` that normalizes OCR text (strips dots, dashes, middle dots) and matches against the `^[A-Z]{3}[0-9]{3}$` regex. The camera view uses AVCaptureSession and AVCapturePhotoOutput; on capture, the Coordinator runs Vision's `VNRecognizeTextRequest` and feeds the candidates to the strategy. The PlateOCRSheet manages a four-state UI (scanning -> processing -> recognized/error) and passes the result back to CreateRecordView.

### 4.3 Design pattern: Strategy

**Where:** `sd-smart-parking/Core/ColombianPlateValidator.swift:15-44`

**One-sentence why:** Decoupling plate format validation from the Vision OCR pipeline lets us add new formats (diplomatic, motorcycle) without touching the camera code.

**One-sentence how it's implemented (not just used):** I defined the `PlateValidationStrategy` protocol, wrote `ColombianPlateStrategy` with a regex and separator-stripping logic, and wired it into the Coordinator via the `findColombianPlate()` free function.

**If asked 'isn't this just SwiftUI doing the work for you?':**
> "SwiftUI gives me `UIViewRepresentable` for the camera bridge. Vision gives me OCR. But the Strategy protocol, the Colombian plate regex, the separator normalization, and the four-state UI state machine — all of that is code I wrote."

### 4.4 Architectural pattern: MVVM

| Layer | File |
|---|---|
| Model/Core | `sd-smart-parking/Core/ColombianPlateValidator.swift` |
| ViewModel (bridge) | `PlateOCRScannerView.swift` Coordinator |
| View | `PlateOCRScannerView.swift` (PlateOCRSheet), `CreateRecordView.swift` |

**One-sentence MVVM defense:** "We separate state and business logic in the ViewModel from rendering in the View, with plain data Models — SwiftUI gives us the reactivity, but the layer separation is our own discipline."

### 4.5 Key code

#### `sd-smart-parking/Core/ColombianPlateValidator.swift:15-18`
```swift
protocol PlateValidationStrategy {
    func findPlate(in candidates: [(text: String, confidence: Float)]) -> PlateMatch?
}
```
**This is the strategy interface. Any plate format can conform. Today we have ColombianPlateStrategy; adding another format is one new struct.**

#### `sd-smart-parking/Core/ColombianPlateValidator.swift:31-44`
```swift
func findPlate(in candidates: [(text: String, confidence: Float)]) -> PlateMatch? {
    for candidate in candidates {
        let stripped = candidate.text
            .uppercased()
            .components(separatedBy: ColombianPlateStrategy.separators)
            .joined()
        let range = NSRange(stripped.startIndex..., in: stripped)
        if ColombianPlateStrategy.regex.firstMatch(in: stripped, range: range) != nil {
            return PlateMatch(plate: stripped, confidence: candidate.confidence)
        }
    }
    return nil
}
```
**Normalizes OCR text — strips separators Vision might detect on Colombian plates (dots, dashes, middle dots) — then matches ^[A-Z]{3}[0-9]{3}$.**

### 4.6 Likely questions and answers

**Q: What makes this a "smart" feature?**
A: It uses Apple Vision's `VNRecognizeTextRequest`, which is a CoreML-based on-device neural text recognition model. The "smart" part is the OCR — on-device AI that recognizes text in camera images. I add domain-specific validation (Colombian plate format) on top.

**Q: Show me where the Strategy pattern is implemented.**
A: Open `ColombianPlateValidator.swift:15`. Point at `PlateValidationStrategy`. Then line 22 for `ColombianPlateStrategy`. The protocol defines the contract; the struct implements the Colombian format. Tests at line 119 of the test file verify the protocol conformance directly.

**Q: What did SwiftUI give you for free, and what did you write?**
A: SwiftUI gives `UIViewRepresentable` for the camera bridge. Vision gives `VNRecognizeTextRequest`. I wrote: the Strategy protocol, the Colombian regex + normalization, the AVCaptureSession/photo pipeline in the Coordinator, the four-state UI (scanning/processing/recognized/error), and 18 tests.

**Q: How did you test this?**
A: 18 tests for `ColombianPlateValidator`. Tests pass synthetic OCR candidates (tuples of text + confidence) and verify: correct plates match, separators are stripped, lowercase is normalized, non-plates are rejected, empty arrays return nil. Two tests verify the protocol conformance directly.

**Q: What happens with a non-Colombian plate?**
A: `ColombianPlateStrategy.findPlate()` returns `nil`, and the UI shows "No valid license plate found. Try again."

**Q: Why not do live frame-by-frame scanning?**
A: Simpler to implement with photo capture, and more reliable — the user controls when to capture. Live scanning would need frame throttling and debouncing. With more time, I'd add it.

**Q: What would you change with more time?**
A: Add live scanning, a confidence threshold to filter low-quality OCR results, and additional plate format strategies (diplomatic, motorcycle).

### 4.7 Evidence it runs

- **Build:** clean
- **Tests:** 18 passing (Swift Testing)
- **Manually verified:** camera opens, capture works, valid plates recognized, invalid shows error, form auto-fills

### 4.8 Known weaknesses

- Only Colombian plates (ABC123) — no other formats
- Still photo only, no live scanning
- No confidence threshold — any Vision confidence is accepted if regex matches
- Only available to Gerente role

---

## 5. Calendar Export & Trip Planner — External Services

**Commit:** `7e1f954`

| | |
|---|---|
| **Feature type** | External Services |
| **Architectural pattern** | MVVM (whole app) |
| **Design pattern** | Protocol-based dependency injection (testing boundary) |
| **One-sentence defense** | "I integrated with iOS Calendar via EventKit to export parking sessions and planned trips, using a protocol boundary for testability." |

### 5.1 Live demo script

**Setup:** Logged in as Usuario with an active parking session. Calendar permission not yet granted (or already granted).

**Demo steps:**
1. Go to the active session card in the dashboard.
2. Tap the **calendar icon** button.
3. If prompted, grant calendar access. **Say:** "The app requests write-only access — `NSCalendarsWriteOnlyAccessUsageDescription`."
4. See the "Event Added" alert. Open iOS Calendar to show the event.
5. **Point at the event and say:** "Title includes the plate, location is the parking name, end time is capped at closing hour."
6. Go back to the dashboard. Tap **"Plan Trip"**.
7. Set arrival and leave times. Note the estimated cost and demand level.
8. Tap **"Add to Calendar"**. Open Calendar to show the planned trip event.

**If something fails live:** Show the test file — `CalendarExportViewModelTests.swift` has 5 tests that verify the mock saves the event correctly.

### 5.2 How it was implemented

I created `CalendarExportViewModel` for instant session export and `TripPlannerViewModel` for the trip planner — both use a `CalendarEventStoring` protocol wrapping `EKEventStore` for testability. `CalendarExportViewModel.exportEvent()` handles authorization, builds an `EKEvent` with the session data, and caps the end time at the closing hour. `TripPlannerSheetView` presents a form with date pickers, validates against operating hours, shows estimated cost and demand level, and exports to Calendar on confirmation.

### 5.3 Design pattern: Protocol-based dependency injection

**Where:** `sd-smart-parking/ViewModels/CalendarExportViewModel.swift:11-28`

**One-sentence why:** `EKEventStore` can't be mocked directly — the protocol wraps its API so both ViewModels can be tested without real calendar access.

**One-sentence how it's implemented (not just used):** I defined `CalendarEventStoring` with four methods, extended `EKEventStore` to conform, and injected it via constructor with a default — tests pass a mock that records saves and simulates authorization states.

**If asked 'isn't this just SwiftUI doing the work for you?':**
> "SwiftUI gives me sheets and forms. EventKit gives me `EKEventStore`. But the protocol extraction, the authorization flow handling, the end-time capping logic, the trip validation, and the cost estimation — all written by me."

### 5.4 Architectural pattern: MVVM

| Layer | File |
|---|---|
| Model | `VehicleRecord.swift`, `ParkingConfig.swift` (existing) |
| ViewModel | `CalendarExportViewModel.swift`, `TripPlannerViewModel.swift` |
| View | `VehicleStatus.swift`, `DashboardView.swift`, `TripPlannerSheetView.swift`, `ParkingClosedCardView.swift` |

**One-sentence MVVM defense:** "We separate state and business logic in the ViewModel from rendering in the View, with plain data Models — SwiftUI gives us the reactivity, but the layer separation is our own discipline."

### 5.5 Key code

#### `sd-smart-parking/ViewModels/CalendarExportViewModel.swift:69-83`
```swift
private func saveEvent(record: VehicleRecord, parkingName: String, closingHour: Int) async {
    let event = store.makeEvent()
    event.title = "Parked at SD Building — \(record.plate)"
    event.location = "\(parkingName), Universidad de los Andes"
    event.startDate = record.timestamp
    let twoHoursLater = record.timestamp.addingTimeInterval(2 * 3600)
    let closingDate = Calendar.current.date(bySettingHour: closingHour, minute: 0, second: 0, of: record.timestamp) ?? twoHoursLater
    event.endDate = min(twoHoursLater, closingDate)
    try store.save(event, span: .thisEvent, commit: true)
}
```
**Builds the calendar event. End time = min(start + 2h, closing hour). Uses the injected `store` (protocol), not `EKEventStore` directly.**

#### `sd-smart-parking/ViewModels/CalendarExportViewModel.swift:11-16`
```swift
protocol CalendarEventStoring {
    func authorizationStatus(for entityType: EKEntityType) -> EKAuthorizationStatus
    func requestWriteOnlyAccessToEvents() async throws -> Bool
    func save(_ event: EKEvent, span: EKSpan, commit: Bool) throws
    func makeEvent() -> EKEvent
}
```
**The testing boundary. Both ViewModels depend on this protocol, not on `EKEventStore` directly.**

### 5.6 Likely questions and answers

**Q: What external service does this integrate with?**
A: iOS Calendar via EventKit (`EKEventStore`). It's an external service because the Calendar is a system-level data store shared across apps.

**Q: Show me where the pattern is implemented.**
A: Open `CalendarExportViewModel.swift:11`. Point at `CalendarEventStoring`. Then line 18 for the `EKEventStore` extension. Then line 39 for constructor injection.

**Q: What did SwiftUI give you for free, and what did you write?**
A: SwiftUI gives Forms, DatePickers, sheets. EventKit gives the store API. I wrote: the protocol, the authorization handling, the event construction with end-time capping, the trip planner validation and cost estimation, and 19 tests.

**Q: How did you test this?**
A: 19 tests. `MockCalendarEventStore` returns configurable authorization statuses and records saved events. Tests verify: events are saved with correct title/location/times, denied access shows alert, save errors show alert, end time is capped at closing hour, cost estimation is correct, validation rejects invalid hours.

**Q: What happens if the user denies calendar access?**
A: `authorizationStatus` returns `.denied`, the ViewModel calls `showDeniedAlert()`, and the user sees "Enable calendar access in Settings."

**Q: What would you change with more time?**
A: Let users customize the event duration for instant export. Add conflict detection (requires full calendar access, not just write-only). Support event updates/deletion.

### 5.7 Evidence it runs

- **Build:** clean
- **Tests:** 19 passing (Swift Testing)
- **Manually verified:** export creates event, trip planner validates times, cost updates, Calendar shows events

### 5.8 Known weaknesses

- End time defaults to +2h, not customizable
- Write-only access — can't check for calendar conflicts
- Trip planner doesn't verify real-time spot availability
- Pattern is a testing boundary extraction, not a traditional Strategy — be honest about the distinction
