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

_**Proposed Solution: Smart Parking SD**_

A mobile application integrated with parking infrastructure that provides:

* Real-time availability

* Reservation system

* Estimated waiting time

* Entry control integration

* Internal guidance

* Analytics dashboard for administrators

How It Solves the Problem

The system addresses root causes:
<img alt="Captura de pantalla 2026-02-06 a la(s) 7 11 30 a m" src="https://github.com/user-attachments/assets/b5e5e3bd-61c9-4033-9138-b7cdde6f389f" />

### Expected Impact :

* Reduced congestion

* Improved user satisfaction

* Better parking utilization

* Faster decision making


## Solution Description Predictive Parking Management System

### Core Mechanism

A mobile application that combines **physical sensor data** from the SD building's toll barrier with **anonymous, trip-based user telemetry** (GPS + accelerometer) to provide real-time availability predictions and queue estimates.

### How It Works

#### Data Collection
- **Toll barrier sensors**: Track entry/exit events to maintain accurate spot count
- **User devices**: Collect GPS/accelerometer data only during active trips to university (geofenced area)
- **Data pipeline**: Anonymous telemetry uploaded to central system, no persistent user identification

#### Queue Detection
- **Geofenced monitoring**: When users enter defined perimeter around parking entrance, movement patterns (speed, clustering, stop-start behavior) infer queue presence and length
- **No manual reporting**: Purely passive detection based on aggregate movement signatures

#### Predictive Intelligence
Users receive:
- Current available spots (from barrier sensor)
- Estimated queue wait time (from geofenced movement analysis)
- Probability of securing spot given current distance and time (ML model trained on historical patterns)
- Demand forecast based on time of day, academic calendar, historical turnover rates

#### Failure Handling
- **Local cache**: App stores recent predictions for offline functionality
- **Physical sensor redundancy**: Barrier data serves as ground truth when telemetry is sparse
- **Historical fallback**: System defaults to time-based averages when real-time data is insufficient
- **Network resilience**: Last known state displayed with staleness indicator

### Technical Architecture

```
Toll Barrier → Spot Counter → Central Database
                                    ↓
User Devices → GPS/Accel → Geofence Filter → Queue Detector → ML Models → Predictions
                                    ↓
                              Historical Store
```

### Value Proposition

**Current state**: Arrive early, hope for the best, no information, waste time in queue  
**With system**: Know before you arrive, data-driven decisions, reduced uncertainty

### Deployment Strategy

**Phase 1 (MVP)**: Barrier sensor integration + manual check-in for data bootstrapping  
**Phase 2**: Passive detection layer once baseline established  
**Phase 3**: Predictive models after sufficient training data (est. 4-6 weeks)

