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
The Predictive Parking Management System eliminates the guesswork from university parking by providing real-time availability forecasts before drivers leave home. By combining toll barrier sensors with anonymous, trip-based telemetry from user devices, the system delivers actionable intelligence: current spot availability, estimated queue times, and probability of securing parking based on time of arrival. Users make informed decisions—whether to leave now, wait 20 minutes, or choose an alternative lot—rather than gambling on availability and wasting time in unpredictable queues. The system operates passively during active trips, requires no manual reporting, and preserves privacy through anonymous data aggregation. Unlike static signage or manual check systems, this solution learns from behavioral patterns and adapts predictions in real-time as demand shifts, transforming parking from a frustrating lottery into a predictable, data-driven experience.
### Core Mechanism

Mobile app combining **toll barrier entry/exit counter** with **anonymous trip-based GPS/accelerometer data** to predict parking availability and queue times.

### Data Sources

1. **Barrier counter**: Tracks entries/exits → real-time spot availability
2. **Active trips**: Users who started trip to SD building = demand tracking
3. **Queue detection**: Users with intent + at parking location + stationary (low accelerometer activity) = actual queue
4. **Trip telemetry**: GPS distance, movement patterns, arrival times (collected only during active trips)
5. **User intent signals**: "Still going" / "Looking elsewhere" buttons → real-time demand adjustment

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
    N --> P[Push notification:<br/>Did you get a spot?]
    O --> P
    P --> Q[Feedback to model]
    Q --> R[Update predictions for other users]
    L --> R
```

### Prediction Model

- **Type**: Time series forecasting on historical arrival/departure patterns
- **Features**: Time of day, day of week, current occupancy, queue length, weather, academic calendar
- **Labels**: User feedback (got spot / didn't get spot) + barrier count validation

### Failure Handling

- Sparse data (low adoption): Predictions include confidence intervals and error margins
- Network loss: Cached predictions with staleness timestamp
- GPS drift: Geofence boundaries have tolerance buffer
- Model uncertainty: Falls back to historical averages

### Privacy Model

- No persistent user IDs
- Data collected only during active trips
- Geolocation discarded after queue inference
- Aggregated patterns stored, not individual trajectories


