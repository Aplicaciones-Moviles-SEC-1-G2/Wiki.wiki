# MS4 – Team 12


## 1. Problem Description and Proposed Solution

### 1.1 Selected Problem
Students and teachers who drive to campus often have difficulty finding available parking spaces. Even regular visitors may not know which parking areas have availability at specific times, causing delays, stress, and loss of time before classes or activities.

### 1.2 Proposed Solution
A mobile application that shows real-time parking availability on campus, recommends the closest available parking areas, and helps users navigate to them so they can park faster and plan their arrival more efficiently.
---

## 2. Personas
### 2.1 New Analytics Persona
![Analytics Persona drawio](https://github.com/user-attachments/assets/8f55c246-4791-4b5d-9403-d72165e319c2)


---

## 3. PAS Diagram (Problems – Alternatives – Solutions)
The diagram must meet the minimum number of items according to the group size:

| Group Size      | Minimum PAS Items |
|-----------------|-------------------|
| 3 people        | 6                 |
| 4 people        | 8                 |
| 5 people        | 10                |
| 6 people        | 12                |


| Scenario | Persona / Focus | Problem | Alternatives | Solution |
|-----------|----------------|----------|--------------|-----------|
| 1. The Predictive Professional | Javier (Student with tight schedule) | Needs to know if a parking spot will be available at 2:00 PM after an external meeting to avoid being late to class. | Cuts meetings short to arrive early “just in case” or calls security to ask about the queue status. | Predictive occupancy tool using historical data to forecast availability for specific future time slots. |
| 2. The Real-Time Commuter | Students (Daily drivers) | Drivers arrive at the SD entrance and find it full, causing bottlenecks and preventing timely access to alternative lots. | Check informal WhatsApp groups or rely on Waze traffic colors to estimate congestion. | Live status dashboard with real-time spot counter and “Full” push notifications before reaching the congestion zone. |
| 3. The Flow Optimizer | Security / Operations | Manual verification of IDs and permits at the gate creates entry bottlenecks and spills traffic into public roads. | Guards manually check stickers or digital IDs, resulting in stop-and-go entry flow. | Automated access system using License Plate Recognition (LPR) or high-speed QR scanning for seamless entry. |
| 4. The Rerouting Strategy | Urban Mobility / City Impact | No organized redirection when SD lot is full, increasing congestion in nearby streets. | Drivers circle blocks repeatedly or park illegally, risking fines or towing. | “Overflow Integration” feature suggesting nearby partner lots with pre-negotiated university rates. |
| 5. The Reservation Seeker | Laura (Student during exam week) | Needs to guarantee a parking spot during high-demand hours like midterms or finals. | Arrives extremely early or risks not finding parking at all. | Smart reservation system allowing students to book specific spots within a defined time window. |
| 6. The Spot Hunter | New Students / Visitors | Visitors are unfamiliar with the parking layout and waste time locating open spaces. | Follow other cars hoping they leave or drive randomly through floors. | Interactive parking map guiding users to specific available spots in real time. |
| 7. The Exit Efficiency Manager | Administration / Finance | Long exit queues caused by manual payment verification slow down vehicle flow. | Staff manually verify tickets or implement physical payment booths. | Automatic billing through License Plate Recognition with digital payment integration. |
| 8. The Data-Driven Planner | University Administration | Lack of historical data on parking usage prevents strategic infrastructure planning. | Manual counting or periodic physical audits of parking lots. | Analytics dashboard with occupancy trends, peak-hour heatmaps, and predictive demand reports. |
| 9. The Sustainability Advocate | Sustainability Office | Excess vehicle circulation increases emissions and contradicts sustainability goals. | Promote carpooling without accurate parking usage data. | Real-time spot guidance reducing internal circulation and supporting eco-efficiency metrics. |
| 10. The Queue Analyzer | Daily Drivers | Drivers cannot estimate how long they will wait before entering the parking lot. | Call friends inside campus or guess based on visible traffic. | Real-time queue length visualization with estimated waiting time indicators. |
| 11. The Security Controller | Campus Security | No precise vehicle entry/exit logs in case of incidents or investigations. | Review manual logs or camera footage after incidents occur. | Centralized digital log system with automated plate tracking and searchable history. |
| 12. The Peak-Hour Strategist | Commuting Students | Students are unaware of the least congested times to arrive on campus. | Trial-and-error arrival times based on past experiences. | Predictive congestion analytics suggesting optimal arrival windows based on historical patterns. |



<!-- 
- Follow the conventions seen in class/book.
- Insert the image with alt text and, if possible, include a link to the source file (draw.io, Lucidchart, etc.).
- Ensure the image is sharp (not pixelated).
-->



---

## 4. Context Canvas

<img  alt="Context Canvas drawio" src="https://github.com/user-attachments/assets/523d4b4e-287c-4068-9bb9-df9bcb1cc998" />



---

## 5. Business Questions
Deliver **10 business questions** distributed as follows:

| Type | Required Quantity | # Question |
|------|-------------------|------------|
| 1    | 1                 | 1          |
| 2    | 4                 | 4          |
| 3    | 3                 | 3          |
| 4    | 1                 | 1          |
| 5    | 1                 | 1          |
| **Total** | **10**        |            |

<!-- 
- Write each question clearly and specifically.
- Explicitly indicate the type (1 to 5) according to the course classification.
- Prepare these questions so they can later be mapped in the VD Map.
-->

| #   | Type | Business Question                                                                     |
|-----|------|---------------------------------------------------------------------------------------|
| 1   | 1    | <!-- What is the overall user behavior in the last week? -->                          |
| 2   | 2    | <!-- Which app features generate the highest retention? -->                           |
| 3   | 2    | <!-- ... -->                                                                          |
| 4   | 2    | <!-- ... -->                                                                          |
| 5   | 2    | <!-- ... -->                                                                          |
| 6   | 3    | <!-- ... -->                                                                          |
| 7   | 3    | <!-- ... -->                                                                          |
| 8   | 3    | <!-- ... -->                                                                          |
| 9   | 4    | <!-- How does time spent in the app correlate with in-app purchases? -->             |
| 10  | 5    | <!-- What impact would a change in the interface have on user satisfaction? -->      |

<!-- *Note: Adjust the questions according to your problem and solution.* -->

---

## 6. VD Map (Value Discovery Map)

![index](https://github.com/user-attachments/assets/1efda14f-da26-427a-982e-995ab10d29da)
## Visualization-Data Map: Predictive Parking Management System

**Business Objective:** This VD map defines the data architecture required to transform university parking from a frustrating uncertainty into a predictable, data-driven experience. By systematically mapping how each business question is answered—from real-time availability predictions to revenue generation opportunities—the diagram ensures technical implementation aligns with strategic goals: reducing user stress, optimizing facility utilization, and creating monetizable insights.

**Business Importance:** The VD map serves as a blueprint for prioritizing development resources and measuring ROI across four strategic dimensions: (1) operational excellence through telemetry monitoring, (2) user retention through predictive notifications, (3) product optimization through feature analytics, and (4) revenue diversification through data partnerships. By consolidating 8 databases to serve 10 distinct business needs, the architecture demonstrates cost-efficient data reuse while maintaining the flexibility to answer evolving stakeholder questions without rebuilding infrastructure.

---

**Methodology:** The diagram follows the VD map approach with four component types flowing left-to-right:

1. **Databases (Cylinders)** - 8 consolidated data sources including Sensor Logs, Trips, Users, Historical Patterns, Prediction Model, Config, Feedback, and External Partners. Dotted cylinders represent future/external sources not yet implemented.

2. **Aggregation Nodes (Circles)** - Processing logic that transforms raw data through calculations, filtering, ML models, and statistical operations (e.g., "ML probability 10-min forecast", "Avg retrieval time vs 1.5s threshold").

3. **Visualizations (Rectangles)** - Output formats presenting processed data to stakeholders: dashboards, charts, push notifications, in-app banners, and BI reports.

4. **Questions (Colored Ovals)** - Business objectives answered by the visualizations, color-coded by type:
   - Orange (Type 1): System telemetry
   - Blue (Type 2): Direct user experience improvements  
   - Green (Type 3): Feature analysis for product decisions
   - Brown (Type 4): Data monetization opportunities
   - Purple (Type*): Multi-purpose hybrid questions

**Key Insight:** The architecture demonstrates efficient data reuse—shared databases feed multiple processing pipelines, enabling diverse business intelligence from consolidated data sources while maintaining separation of concerns between operational, analytical, and external data systems.
