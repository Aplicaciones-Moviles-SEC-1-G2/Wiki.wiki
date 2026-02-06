# Micro Sprint 3

## 1. Brainstorming Process & Evidence

### 1.1 Methodology Used

The brainstorming process followed the Design Thinking framework taught in class:

* Empathize

* Define

* Ideate

* Prototype

This approach focuses on understanding users and validating hypotheses continuously through observation and experimentation. 


The initial hypotheses were based on:

* Interviews

* Observations

* Situations

* Journey maps

* Empathy maps

These artifacts are recommended as part of the empathize stage that we were thought in class.



### 1.2 Empathize – Understanding the Problem

The team conducted an interviews with a former Uniandes student/users who frequently used the SD parking lot.

Key findings:

* Drivers do not know parking availability before arriving.

* External queues create heavy congestion.

* Parking management is manual and inefficient.

* Users feel stress and uncertainty.

* Some users stop trying to park there.

Users value:

* Predictability

* Safety

* Proximity

* Time efficiency

###  Evidence:

1. Interview transcript 

2. Journey Map

3. Situations (What–How–Why)

4. Empathy Maps



### 1.3 Define – Problem Framing

Using the PAS structure from class:

****Problems****

*  Lack of real-time information

*  Long queues outside the parking

*  Uncertainty when arriving

*  Wasted time

*  Alternatives currently used

*  Searching informal parking

*  Arriving very early

*  Avoiding the SD parking completely

****Solution hypothesis****
A smart parking mobile system that provides visibility, reservation, and guidance.

This approach aligns with identifying pain points and alternatives to discover opportunities. 



### 1.4 Ideate – Divergence Phase

We applied a divergent brainstorming strategy, generating ideas without filtering.

Ideas generated:

* Real-time availability counters

* Mobile app

* Parking reservation

* Smart barriers

* License plate recognition

* Sensors in parking spaces

* Predictive analytics

* Digital signage

* Manual process improvements

### 1.5 Convergence Phase

Ideas were evaluated using:

*  Feasibility

*  Impact

* Scalability

* Adoption potential

****Selected solution:****

****__Smart Parking Mobile System__****

This process follows the diverge → converge model taught in class. 


### 1.6 Evidence of Brainstorming


*  Idea boards

*  Journey maps

*  Situation analysis

* Sketches of prototype

##  2. [Decision Process](#decision-process)
### Selection Methodology:
Technique Used: Evaluation Matrix

Each idea was evaluated based on:

<img alt="Captura de pantalla 2026-02-06 a la(s) 7 08 34 a m" src="https://github.com/user-attachments/assets/837b9603-bb70-4322-a5e2-a652f57ddcc3" />

### ### Reason for selection:

* Solves root cause (lack of information)

* Does not require major infrastructure changes

* High user adoption potential

3. [Empathy Maps](#empathy-maps)
   - [Empathy Map 1](#empathy-map-1)
   - [Empathy Map 2](#empathy-map-2)
   - [Empathy Map 3](#empathy-map-3)
   - [Empathy Map 4](#empathy-map-4)
   - [Empathy Map 5](#empathy-map-5)
4. [User Personas](#user-personas)
   - [Persona 1](#persona-1)
   - [Persona 2](#persona-2)
   - [Persona 3](#persona-3)
5. Solution Description
## Solution Description: Predictive Parking Management System

### General Description

The Predictive Parking Management System eliminates the guesswork from university parking by providing real-time availability forecasts before drivers leave home. By combining toll barrier sensors, university ID access controls, and license plate recognition with anonymous trip-based telemetry from user devices, the system delivers actionable intelligence: current spot availability, estimated queue times, and probability of securing parking based on time of arrival. Users make informed decisions—whether to leave now, wait 20 minutes, or choose an alternative lot—rather than gambling on availability and wasting time in unpredictable queues. The system operates passively during active trips, requires no manual reporting, and preserves privacy through anonymous data aggregation. Unlike static signage or manual check systems, this solution learns from behavioral patterns and adapts predictions in real-time as demand shifts, transforming parking from a frustrating lottery into a predictable, data-driven experience.

### Core Mechanism

Mobile app combining **university ID access controls**, **license plate recognition**, and **toll barrier counters** with **anonymous trip-based GPS/accelerometer data** to predict parking availability, queue times, and enable frictionless payment.

### Data Sources

1. **University ID access system**: Authenticates entry/exit, tracks spot availability, enables identity-based features
2. **License plate reader**: Validates vehicle access, calculates availability, enables automatic payment for non-ID users
3. **Barrier counter**: Redundant availability tracking (validates ID/LPR data)
4. **Active trips**: Users who started trip to SD building = demand tracking
5. **Queue detection**: Users with intent + at parking location + stationary (low accelerometer activity) = actual queue
6. **Trip telemetry**: GPS distance, movement patterns, arrival times (collected only during active trips)
7. **User intent signals**: "Still going" / "Looking elsewhere" buttons → real-time demand adjustment
8. **QR code scans**: Location markers for parking spot memory

### System Flow

```mermaid
graph TD
    A[User opens app] --> B[Show current prediction:<br/>- Available spots<br/>- Queue estimate<br/>- Success probability<br/>- Estimated arrival wait time]
    B --> C{User decision}
    C -->|Start trip to SD| D[GPS tracking begins]
    C -->|Look elsewhere| E[End]
    D --> F[Update demand forecast<br/>User added to active trips]
    F --> G{Approaching parking?}
    G -->|Yes| H[Update prediction with<br/>current distance/time]
    G -->|No| I[Continue monitoring]
    H --> J{Still going?}
    J -->|Yes| K[User arrives at location]
    J -->|Looking elsewhere| L[Remove from demand count]
    I --> K
    K --> M{Stationary + in geofence?}
    M -->|Yes| N[Add to queue count]
    M -->|No| O[Continue monitoring]
    N --> P[University ID/LPR validates entry<br/>Automatic payment processed]
    O --> P
    P --> Q[User scans QR code to save spot location]
    Q --> R[Push notification:<br/>Did you get a spot?]
    R --> S[Feedback to model]
    S --> T[Update predictions for other users]
    L --> T
```

### Smart Features

**Frictionless Access & Payment**
- **University ID integration**: Students use institutional ID for barrier access—system automatically debits parking tariff from in-app wallet balance
- **License plate recognition**: Alternative access method for users without ID cards—automatic payment processing and vehicle validation
- **In-app wallet**: Pre-loaded balance enables seamless exit without manual payment interactions

**Enhanced User Experience**
- **QR code parking markers**: Each spot displays scannable code—users record location in app for easy vehicle retrieval
- **Spot finder**: Navigate back to parked vehicle using saved QR location data

**Data Triangulation**
- Cross-validation between university ID logs, license plate detections, and barrier counts ensures accurate availability calculations and reduces sensor failure impact

### Prediction Model

- **Type**: Time series forecasting on historical arrival/departure patterns
- **Features**: Time of day, day of week, current occupancy, queue length, weather, academic calendar, university ID entry/exit logs
- **Labels**: User feedback (got spot / didn't get spot) + university ID/LPR validation + barrier count confirmation

### Failure Handling

- Sparse data (low adoption): Predictions include confidence intervals and error margins
- Network loss: Cached predictions with staleness timestamp
- GPS drift: Geofence boundaries have tolerance buffer
- Model uncertainty: Falls back to historical averages
- Sensor redundancy: University ID, LPR, and barrier counter provide overlapping availability data

### Privacy Model

- No persistent user IDs in telemetry data
- Data collected only during active trips
- Geolocation discarded after queue inference
- Aggregated patterns stored, not individual trajectories
- University ID and license plate data handled per institutional data policies (separate from anonymous telemetry system)
- Payment records follow standard financial data retention requirements