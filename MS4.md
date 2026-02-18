# Index
- [1. Problem Description and Proposed Solution](#1-problem-description-and-proposed-solution)
  - [1.1 Selected Problem](#11-selected-problem)
  - [1.2 Proposed Solution](#12-proposed-solution)
- [2. Personas](#2-personas)
  - [2.1 New Analytics Persona](#21-new-analytics-persona)
- [3. PAS Diagram (Problems – Alternatives – Solutions)](#3-pas-diagram-problems--alternatives--solutions)
- [4. Context Canvas](#4-context-canvas)
- [5. Business Questions](#5-business-questions)
  - [Type 1 - App's Telemetry (1 question)](#type-1---apps-telemetry-1-question)
  - [Type 2 - Direct User Experience Improvement (4 questions)](#type-2---direct-user-experience-improvement-4-questions)
  - [Type 3 - Features Analysis (3 questions)](#type-3---features-analysis-3-questions)
  - [Type 4 - Benefits from Data (1 question)](#type-4---benefits-from-data-1-question)
  - [Type* - Multiple Types (1 question)](#type---multiple-types-1-question)
- [6. VD Map (Value Discovery Map)](#6-vd-map-value-discovery-map)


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

### Type 1 - App's Telemetry (1 question)
1. **Q1:** What is the average retrieval time for available spots data from the sensor layer to the prediction engine, and does it exceed our 1.5-second threshold during peak hours?

2. **Q2:** Which are the features or specific screens were the app can get crashed, and what is triggering that crash?

### Type 2 - Direct User Experience Improvement (4 questions)
3. **Q3:** Based on current occupancy rates and historical patterns, what is the probability that a user departing now will secure a parking spot within 10 minutes of arrival at SD building?

4. **Q4:** For users who frequently arrive between 7:00-9:00 AM, what is the optimal departure time window that maximizes their likelihood of finding available parking without excessive waiting?

5. **Q5:** When the predicted queue time exceeds 15 minutes, at what threshold of predicted failure probability should the system recommend users to desist from attempting SD building parking lot?

6. **Q6:** When queue length or predicted waiting time changes drastically (increases by >50% within 5 minutes) for users already in active trips, at what distance threshold from SD building should the system notify them to desist?

### Type 3 - Features Analysis (3 questions)
7. **Q7:** What percentage of users check parking availability predictions but do not actively use the trip-based telemetry feature, and would removing the passive tracking requirement increase adoption rates?

8. **Q8:** Among users who receive "high congestion" warnings for SD building parking lot, what proportion desist from their trip versus proceeding anyway, and what is their actual success rate in securing parking compared to the prediction?

9. **Q9:** Which UI elements in the prediction dashboard (current availability, queue estimate, probability forecast, desist recommendations) receive the least engagement, indicating candidates for redesign or removal?

10. **Q10:** Which are the most used and less used screens of the app in terms of the mean amount of time that the user takes in each of the screens?



### Type 4 - Benefits from Data (1 question)
11. **Q11:** What are the peak demand patterns and capacity utilization rates across all university parking facilities that could be monetized by selling anonymized parking behavior insights to urban planning consultants or smart city infrastructure companies?

12. **Q12:** What are the specifics moments of the day where the parking capacity of the SD building gets fully occupied? We can monetize this by selling advertising of other nearby parkings through notifications to users who need to park near the university.

### Type* - Multiple Types (1 question)
13. **Q13:** What percentage of users who receive accurate "desist" notifications (when predicted availability falls below 20%) actually follow the recommendation versus ignoring it, and could gamifying compliance (rewards points, fee discounts) both improve prediction model accuracy through better feedback loops and generate revenue through partnership with campus merchants?

14. **Q14:** Are the users receiving an accurate number of available spots and cars in the queue all the time? 
**Description:** Type 2, because it can give us feedback about the user experience, and Type 3, because it give us clues about the functioning of the available spots and queue prediction functionalities, so we can decide if we need to update them.

---

## 6. VD Map (Value Discovery Map)

![index](https://github.com/user-attachments/assets/1efda14f-da26-427a-982e-995ab10d29da)
## Visualization-Data Map: Predictive Parking Management System

**Business Objective:** This VD map defines the data architecture required to transform university parking from a frustrating uncertainty into a predictable, data-driven experience. By systematically mapping how each business question is answered—from real-time availability predictions to revenue generation opportunities—the diagram ensures technical implementation aligns with strategic goals: reducing user stress, optimizing facility utilization, and creating monetizable insights.

**Business Importance:** The VD map serves as a blueprint for prioritizing development resources and measuring ROI across four strategic dimensions: (1) operational excellence through telemetry monitoring, (2) user retention through predictive notifications, (3) product optimization through feature analytics, and (4) revenue diversification through data partnerships. By consolidating 8 databases to serve 10 distinct business needs, the architecture demonstrates cost-efficient data reuse while maintaining the flexibility to answer evolving stakeholder questions without rebuilding infrastructure.

---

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
