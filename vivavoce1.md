# Viva Voce Guide - SD Smart Parking App

---

## CRITERION 10: Justify Design Decisions - Business Questions + VD Map (Max 30 pts)

### Why 14 business questions and how were they classified?

- Followed the 5-type taxonomy from the course (Ch.4): Telemetry, UX Improvement, Features Analysis, Benefits from Data, Multiple
- Covered **all types** to show the analytics engine serves not only the dev team but also end users, product managers, and the business
- Minimum required for a group of 6: 12 PAS → we chose 14 questions for broader coverage
- Each question has: quantitative expected answer, concrete data sources → no vague questions

### Why those specific questions?

- **Q1 (Telemetry)**: Directly from the performance quality scenario — the 1.5s threshold comes from the real-time requirement
- **Q2-Q6 (Type 2 - UX)**: Born from persona pain points → Claudio arrives late, Alejandra wastes 40 min, Sofia has anxiety
- **Q3 spot probability**: Addresses pain #1 across ALL empathy maps → "uncertainty"
- **Q5 desist recommendation**: Comes from PAS #4 (Rerouting Strategy) and PAS #10 (Queue Analyzer)
- **Q7-Q10 (Type 3 - Features)**: Needed to iterate the product — know which features are used and which are not
- **Q11-Q12 (Type 4 - Benefits)**: Revenue model → parking is institutional, but data is monetizable
- **Q13-Q14 (Type 5 - Multiple)**: Combine perspectives — Q14 validates accuracy, critical for user trust

### How were the questions formulated? (Sam/Sam2 Technique)

- Followed the Sam/Sam2 method from Ch.4: for each question we asked "who consumes the answer?", "where does the data come from?", "how is it visualized?"
- Avoided subjective attributes ("is the app good?") → used concrete metrics instead (retrieval time in ms, probabilities 0-100%)
- Each question can be answered "out loud" without ambiguity → Ch.4 test

### Why does the VD Map have 8 databases?

- **Sensor Logs** feeds 9 out of 14 questions → highest impact source → development priority #1
- **6 core + 2 speculative** (Feedback, External with dashed borders)
  - Dashed border = data that doesn't exist yet → following the course convention (Ch.4) for unavailable data
  - This allows planning without committing to building everything at once
- Source reuse: Historical and Config are "shared reference layers" → avoids data duplication

### How are VD Map nodes connected?

- Flow: **Data Sources → Aggregation Nodes → Visualizations → Questions** (arrow direction from Ch.4)
- Each aggregation node documents specific operations (joins, rolling averages, filters)
- Each visualization has a concrete type (line chart, heatmap, push notification) → not generic

### How does the VD Map guide technical decisions?

- Shows that Sensor Logs is the most critical pipeline → invest first in sensor ingestion
- Prediction Model DB has a dual role: input (to validate accuracy) and output (model metrics)
- Speculative sources are deferred → don't build merchant partnerships until core value is validated
- Overlap in aggregation logic across questions → opportunity to reuse pipelines

### How were visualizations chosen?

- **Type 2 → push notifications/in-app banners**: answers go directly to the user on their device (following Ch.4 guidelines)
- **Type 1/3 → dashboards and charts**: consumed by devs/PMs, not end users
- **Type 4 → BI reports**: format for external consumers (urban planners, partners)
- Each visualization documents its specific audience → not one-size-fits-all

---

## CRITERION 11: Justify Decisions - Personas, Empathy Maps, PAS, Context Canvas (Max 30 pts)

### Personas: How were they created and why those?

- **Derived from real research**: interviews with SD parking lot users
- **3 user personas + 1 analytics persona** → covers both direct users and administrative stakeholders
- Each persona represents a **distinct segment** (not the "average user" → anti-pattern from Ch.3)
- Persona = "medoid of an equivalence class" (Ch.3 concept) → groups similar users
- Include: demographics, goals, pain points, technical ability, devices → complete course template

### Why an Analytics Persona?

- The analytics engine needs its own consumer → university administrator
- Without this persona, Type 4 (monetization) and Type 1 (telemetry) questions would have no "owner"
- Connects the VD Map to personas → each visualization has a clear audience

### Empathy Maps: How did we go from personas to empathy maps?

- 4 empathy maps (Claudio, Alejandra, Juan Esteban, Sofia) → one per persona
- Following the 4 dimensions from Ch.3: Thinks, Sees, Feels, Does + Pains/Gains
- Populated with **interview evidence**, not made up
- Each map has a "Connection to Problem" → links insights to the project's central hypothesis

### What insights emerged from the empathy maps?

- **Key insight**: the problem is NOT lack of space, it's **lack of information** → all users seek data before leaving (Sofia checks Waze, Juan looks at the line)
- **Emotional impact**: Alejandra "sometimes skips university entirely" → elevates the problem from inconvenience to **educational barrier**
- **Cascade effect**: Juan sees "aggressive drivers cutting in line" → SD's internal problem affects public roads
- **Incorrect data**: Claudio notes "occupancy data in front of the building is wrong" → justifies the need for accurate real-time data (→ Q14)
- Pains and Gains map directly to features: "peace of mind before leaving" → spot probability indicator (V2)

### PAS: How were the 12 scenarios generated?

- Minimum for a group of 6 = 12 PAS → we met the requirement exactly
- Each PAS originates from a real pain point identified in empathy maps or interviews
- **Divergence-convergence** (Ch.2): first listed all possible problems, then converged on the 12 most relevant
- Alternatives document **what users do TODAY** → validates that the problem exists and has no adequate solution
- Solutions are concrete app features, not abstract ideas

### How do PAS scenarios inform features?

| PAS | Feature it generates |
|-----|---------------------|
| PAS 1 (Predictive Professional) | Predictive occupancy tool → Q3 |
| PAS 2 (Real-Time Commuter) | Live status dashboard → Functional Scenario 4 |
| PAS 5 (Reservation Seeker) | Smart reservation → Functional Scenarios 7-8 |
| PAS 6 (Spot Hunter) | Interactive parking map |
| PAS 8 (Data-Driven Planner) | Analytics dashboard → Q8, Q9 |
| PAS 10 (Queue Analyzer) | Queue length visualization → Q5, Functional Scenario 6 |
| PAS 12 (Peak-Hour Strategist) | Predictive congestion analytics → Q4 |

### Context Canvas: What decisions did it inform?

- **System boundaries**: SD building only, authorized members only → clear scope
- **4 layers**: Personas → Mobile App → External Systems → Backend Services
- **External dependencies identified**: University SSO, Google/Apple Maps, Firebase Cloud Messaging, physical sensors
  - This fed into quality scenario constraints (what if SSO goes down? what if there's no GPS?)
- **Local vs. remote data**: GPS and preferences on the phone, occupancy on backend → architecture decision

### How does the canvas reveal constraints?

- **Connectivity**: user might be in the basement with no signal → need for local cache
- **Sensor dependency**: if a sensor fails, the entire data chain breaks → Q14 (accuracy validation)
- **SSO as a single point of failure**: if Uniandes Auth goes down, nobody can access the app

### Coherence across artifacts

- Personas → define who uses the system
- Empathy Maps → reveal what they need and feel
- PAS → convert needs into problems-alternatives-solutions
- Context Canvas → defines the technical boundaries to implement those solutions
- Business Questions → operationalize insights into measurable questions
- VD Map → traces the data flow to answer those questions
- **Each artifact feeds into the next** → they are not isolated documents

---

## CRITERION 12: Justify Decisions - Functional and Quality Scenarios (Max 30 pts)

### Functional Scenarios: Why those 12?

- Cover the **complete user cycle**: entry (LPR) → park → view availability → reserve → pay → exit
- Directly derived from PAS and Context Canvas features
- Each scenario describes **concrete system behavior**, not just vague user stories
- Include "real" data: exact messages the system displays, specific calculations

### Functional scenario traceability

| Functional Scenario | Origin (PAS/Persona) |
|---------------------|---------------------|
| 1-2. LPR Entry/Exit | PAS 3 (Flow Optimizer), PAS 11 (Security Controller) |
| 3-4. Spot Availability | PAS 2 (Real-Time Commuter), all empathy maps |
| 5-6. Queue Detection + Wait Time | PAS 10 (Queue Analyzer), Juan Esteban empathy map |
| 7-8. Reservation | PAS 5 (Reservation Seeker), Laura persona |
| 9-11. Payment + Receipt | PAS 7 (Exit Efficiency Manager) |
| 12. Overcapacity Alert | PAS 4 (Rerouting Strategy), PAS 9 (Sustainability) |

### Why GPS-based queue detection (Scenario 5)?

- Empathy maps show users want to know the queue BEFORE arriving
- Alternative was physical sensors on the street → out of scope (external infrastructure)
- Phone GPS = data we ALREADY have from the user on an active trip → no additional hardware required

### Why distance-based reservation restriction (Scenario 7)?

- Prevents "ghost reservations" → if someone books from home and doesn't show up, it blocks a spot
- Fairness constraint → aligned with the equity value proposition
- Distance threshold is configurable → stored in Config DB from the VD Map

### Quality Scenarios: Why 12?

- Cover multiple quality attributes: performance, availability, security, usability, scalability, accessibility, eventual connectivity
- Follow the course template (Ch.4): name, quality attributes, app status/context, context changes, system reaction
- Derived from Context Canvas constraints and persona environmental conditions

### What quality attributes did we cover and why?

- **Performance**: 1.5s threshold for sensor data → users need real-time info (central pain point)
- **Availability**: what if the backend goes down? → graceful degradation, show last known data
- **Security**: license plate data is PII → encryption, restricted access (ethics)
- **Scalability**: peak hours = load spikes → the system must scale horizontally
- **Eventual connectivity**: SD basement has poor signal → mandatory local cache
- **Accessibility**: universal design (Ch.2) → VoiceOver/TalkBack for users with disabilities
- **Usability**: GUI responsiveness → following Material Design / HIG (Ch.5)

### How do quality scenarios connect to business questions?

- Q1 (retrieval time < 1.5s) → born from the performance quality scenario
- Q14 (accuracy) → born from the reliability/correctness quality scenario
- Quality scenarios define the **thresholds** that business questions measure

### How will scenarios be used for testing?

- Functional scenarios → functional test cases (defined input/expected output)
- Quality scenarios → benchmarks and load tests (specific thresholds)
- Both are verifiable and measurable → not vague descriptions

---

## CRITERION 13: Justify Use of Design Processes and Artifacts (Max 30 pts)

### What Design Thinking stages did we follow?

1. **Empathize**: interviews with real SD drivers → empathy maps with real data
2. **Define**: from insights we extracted the core problem: "lack of real-time information, not lack of space"
3. **Ideate**: PAS with divergence-convergence → 12 scenarios with alternatives and solutions
4. **Prototype**: Context Canvas + scenarios + mockups as conceptual prototypes
5. **Test**: quality scenarios define how we will validate the solution

### How did user research inform the design?

- **Method**: semi-structured interviews with students and professors who use the SD parking lot
- **Key findings**:
  - Juan Esteban: "if there are more than 4 cars in line, I leave" → threshold for desist recommendation
  - Alejandra: arrives 40 min early → quantifies the time cost of the problem
  - Claudio: occupancy data on the building is wrong → need for an accurate system
  - Sofia: already checks traffic apps → user ready for a digital solution
- **Direct observation**: congestion during peak hours, lines blocking public roads

### How did we validate the problem vs. assume it?

- We did not assume "lack of space" → empathy maps revealed the problem is **informational**
- Interviews confirm: users ALREADY seek information (WhatsApp groups, Waze, calling security) → informal solutions validate the need
- Stakeholder input: security, administration, sustainability office → multiple perspectives

### Artifact flow: observations → solution

```
Interviews / Observation
    ↓
Empathy Maps (insights from real users)
    ↓
Personas (grouping into archetypes)
    ↓
PAS (concrete problems → current alternatives → proposed solutions)
    ↓
Context Canvas (system boundaries, constraints, features)
    ↓
Business Questions (operationalize insights into measurable questions)
    ↓
VD Map (data flow to answer those questions)
    ↓
Functional + Quality Scenarios (detailed specification)
```

### Why is each artifact necessary?

| Artifact | What would happen without it? |
|----------|------------------------------|
| Empathy Maps | We'd design for the "average user" → generic solution |
| Personas | We couldn't prioritize features by segment |
| PAS | We'd have no record of rejected alternatives → revisiting decisions |
| Context Canvas | We wouldn't know external dependencies or technical constraints |
| Business Questions | Analytics engine with no clear purpose |
| VD Map | We wouldn't know what data to collect or which pipelines to build first |
| Scenarios | Developers wouldn't know what to build or how to test it |

### Was the process iterative or sequential?

- **Iterative**: while building the Context Canvas we discovered the Analytics Persona was missing → went back to personas
- When defining Q5 (desist threshold) we realized we needed GPS distance data → updated the Context Canvas
- When mapping the VD Map, we identified that Feedback DB was speculative → marked with dashed border to defer

### How did we resolve stakeholder conflicts?

- Students want to reserve anytime → but fairness demands limits
- Solution: reservation with arrival validation (Scenario 8) + distance restriction (Scenario 7)
- Administration wants complete data → but privacy limits tracking
- Solution: tracking opt-in (Q6 analyzes adoption without mandatory tracking)

### Critical decisions and their justification

| Decision | Justification |
|----------|---------------|
| SD building only (not entire campus) | Realistic scope, validate in one building first |
| LPR instead of manual QR | PAS 3: current bottleneck is manual verification |
| GPS for queue, not physical sensors | Out of scope to install hardware on public roads |
| Reservation with time window | Prevent ghost reservations (fairness) |
| 2 speculative DBs (Feedback, External) | Don't build what hasn't been validated |
| Push notifications for Type 2 | User needs info on their device, not on a web dashboard |

### What did we learn from the design process?

- The real problem was different from the initial assumption (information, not space)
- Users already have "informal solutions" → the app must be better than WhatsApp groups
- Quality scenarios reveal corner cases that functional scenarios don't cover
- The VD Map is the most powerful tool for prioritizing technical development

### How would we improve the process?

- More validation rounds with real users (clickable prototypes)
- Early A/B testing of dashboard visualizations
- Involve SD security earlier in the process
- Journey maps would complement empathy maps to see the full temporal flow


