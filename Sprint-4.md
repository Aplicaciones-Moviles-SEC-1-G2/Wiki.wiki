# Wiki for the fourth and final sprint

### Ethics video link:

# Features implemented

# 1. Notifications Feature - Mateo Rincon for IOS

## Overview

The Notifications feature provides a proactive and reactive local alert system designed to optimize driver flow toward the SD Building parking facility. The system leverages iOS local push notifications through the `UserNotifications` framework to keep users informed about parking availability and connectivity changes in real time.

The feature focuses on two critical operational scenarios:

- **Critical Capacity Alert (Threshold Notification)**  
  Instantly notifies the user when the number of available parking spots drops below a custom threshold configured by the user.

- **Connection Loss Alert (Basement Mode)**  
  Detects when the user enters areas without network coverage (e.g., underground parking levels) and displays the last valid known parking availability status using locally cached data.

---

# Architecture Overview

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

# Core Functionalities

## 1. Critical Capacity Threshold Notifications

### Description

Users can configure a personalized parking availability threshold through the application interface.

When the number of free parking spots becomes lower than the configured value, the system immediately triggers a local notification.

### User Configuration

- Adjustable range: `1 - 60` available spots
- UI Component: `Stepper`
- Persistence mechanism: `UserDefaults`

### Notification Trigger Logic

```swift
if availableSpots < userThreshold {
    sendLocalNotification()
}
```

### Purpose

This functionality allows drivers to make informed decisions before arriving at the building, reducing unnecessary traffic and congestion.

---

## 2. Basement Mode (Offline Connectivity Detection)

### Description

The system detects network connectivity loss using Apple's `Network` framework (`NWPathMonitor`).

When the device loses connectivity:

1. The app immediately switches to offline mode.
2. The latest cached parking state is retrieved locally.
3. A local notification informs the user about the last known parking availability.

### Example Scenario

```text
User enters underground parking →
Network signal is lost →
App retrieves cached parking snapshot →
Notification is dispatched instantly
```

### Benefits

- Provides continuity during connectivity interruptions
- Maintains usability inside underground parking levels
- Avoids dependency on real-time backend access

---

# Local Persistence Strategy

## UserDefaults Storage

The feature uses `UserDefaults` for lightweight and low-latency local persistence.

### Stored Key

```text
parking_spot_threshold
```

### Storage Behavior

- The threshold value is saved synchronously every time the user updates the `Stepper`.
- During manager initialization:
  - The value is automatically restored from local storage.
  - If no value exists, the system defaults to:

```text
Default Threshold = 5 free spots
```

### Design Rationale

Using local storage avoids:

- Unnecessary cloud database reads
- Additional Firebase costs
- Network latency for preference retrieval

---

# Offline Cache Strategy

## SpotArrayMap Data Structure

To support offline operation, the application maintains a local in-memory cache of parking spot states.

### Core Component

```text
SpotArrayMap
```

### Design Characteristics

The structure is implemented using low-level array-based principles optimized for fast access and updates.

### Time Complexity

| Operation | Complexity |
|---|---|
| Insert | O(logN) |
| Update | O(logN) |
| Search | O(logN) |

The implementation relies on:

- Ordered arrays
- Binary search algorithms
- Unique spot identifiers

### Operational Flow

While the application remains online:

1. Live parking updates are continuously received from `ParkingViewModel`
2. The cache is updated in real time
3. The latest parking state snapshot is preserved locally

When connectivity is lost:

1. The cached snapshot becomes the primary data source
2. Availability calculations are performed locally
3. Notifications are dispatched without backend dependency

---

# Concurrency & Threading Model

## Grand Central Dispatch (GCD) Implementation

The system uses a structured concurrency model based on `Grand Central Dispatch` to prevent UI degradation caused by heavy parking data processing.

---

## Main Queue Responsibilities

```swift
DispatchQueue.main
```

### Responsibilities

- SwiftUI rendering
- User interaction handling
- Updating `@Published` reactive properties
- Notification banner presentation

### Goal

Maintain smooth UI performance at approximately:

```text
60 FPS
```

---

## Background Queue Responsibilities

```swift
DispatchQueue(label:qos:)
```

### QoS Level

```text
.userInitiated
```

### Responsibilities

- SpotArrayMap updates
- Free spot counting
- Threshold evaluation
- Passive network monitoring
- Cache synchronization

### Design Benefits

- Prevents dropped frames
- Avoids UI blocking
- Isolates computationally expensive operations

---

## Native Delegate Coordination

The system adopts:

- `NSObject`
- `UNUserNotificationCenterDelegate`

to safely coordinate communication between background processing and UI presentation threads.

This guarantees that all visual notification rendering occurs safely on the main thread.

---

# Network Connectivity Scenarios

The system predicts and reacts to connectivity changes using:

```swift
NWPathMonitor
```

---

## Scenario 1 — Online Mode

| Property | Value |
|---|---|
| Network Status | `path.status == .satisfied` |
| Data Source | Remote Server / ParkingViewModel |
| Cache State | Continuously Updated |

### Behavior

- Live parking data is streamed continuously
- SpotArrayMap cache remains synchronized
- User threshold is evaluated dynamically

---

## Scenario 2 — Connection Loss (Basement Mode)

| Property | Value |
|---|---|
| Network Status | `path.status == .unsatisfied` |
| Data Source | Local Cache (SpotArrayMap) |
| Connectivity | Offline |

### Behavior

- Connectivity loss is detected instantly
- The cached parking snapshot becomes active
- Local notification is dispatched immediately

### Objective

Provide uninterrupted parking awareness in underground levels or low-signal environments.

---

## Scenario 3 — Sandbox Simulation Mode

| Property | Value |
|---|---|
| Physical Network | Unmodified |
| Data Source | Injected Test Parameters |
| Purpose | UX Validation |

### Behavior

The system bypasses real parking data and sends controlled test notifications directly to the iOS notification subsystem.

### Purpose

Allows developers and testers to validate:

- Notification appearance
- Sound behavior
- Timing
- UX interactions

without affecting production parking state data.

---

# Frameworks & Technologies

| Technology | Purpose |
|---|---|
| `UserNotifications` | Local notification delivery |
| `UserDefaults` | Persistent local settings |
| `NWPathMonitor` | Network connectivity monitoring |
| `Grand Central Dispatch (GCD)` | Concurrency management |
| `SwiftUI` | Reactive UI rendering |
| `@Published` | State synchronization |
| `SpotArrayMap` | Offline parking cache |

---

# Performance Considerations

## Optimizations Implemented

- Background-thread heavy processing
- Binary-search cache operations
- Synchronous lightweight preference persistence
- Offline-first availability recovery
- Minimal UI-thread workload

## Expected Results

- Stable UI rendering
- Fast notification dispatch
- Reduced backend dependency
- Improved underground usability
- Efficient memory operations

---

# Future Improvements

Potential future enhancements include:

- Remote push notification support
- Historical occupancy analytics
- Predictive parking forecasting
- Cloud-synchronized user preferences
- Adaptive notification frequency
- Multi-building support