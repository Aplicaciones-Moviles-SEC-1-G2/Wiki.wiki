

## Connectivity Scenarios and other items for the  Android team 

| Feature | Scenario | Expected Response (UX/System) |
|--------|---------|------------------------------|
| Occupancy Predictor | Recommendation attempt while being offline | When the user attempts to access the Occupancy Predictor while offline, the app should detect the lack of connectivity and immediately fall back to the cached prediction stored in memory from the last successful API call. Instead of showing an error message or a blank state, the app displays the most recently cached prediction — including the predicted availability percentage, the recommended parking time, the confidence level, and the AI reasoning — along with a subtle indicator informing the user that the data shown corresponds to the last available prediction and may not reflect current conditions. This ensures the user still receives a meaningful and useful response even without an active internet connection, preserving a smooth and uninterrupted experience. |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


## a. Features Delivered in Sprint 3                                                                                                                           
                                                                                                               
  - (Smart Feature) AI Occupancy Predictor with Caching Strategy - Juan David
  - (Context Aware) Floor Recommendation based on daily occupancy average duration - Juan David
  - (External Service) Weather Estimator Card - Juan David
  - (Type 2 BQ - UX) Push notifications when new spots get free based on favorite driver hour - Juan David
  - (Sensor) Navigation Assistance to parking using Google Maps - Juan David                                                                                                      
                                                                                                                                                                 
  ---                                                                                                                                                           

## b. Business Questions

| ID | Question | How | Owner |
|----|----------|-----|-------|
| BQ-PLATES | Which vehicle plates visit the parking most frequently, and what is their average parking duration? | Query the vehicle_records collection using the plate and durationHours attributes. Group records by plate, count total visits per plate, and calculate the average durationHours per plate. Filter only type = "exit" records to ensure duration data is valid. Visualize in a dashboard as a ranked bar chart showing top 10 most frequent plates alongside their average stay duration. | Juan |
| BQ-OCCUPANCY | What is the average parking occupancy percentage for each hour of the day? | Query the parking_occupancy_history collection using the hour and occupancyPercentage attributes. Group all records by hour and calculate the average occupancyPercentage for each hour. Visualize in a dashboard as a bar chart showing the average occupancy percentage per hour of the day. | Juan |
| BQ-DURATION | What is the average parking duration per floor? | Query the vehicle_records collection filtering only type = "exit" records, using the floor and durationHours attributes. Group records by floor and calculate the average durationHours per floor. Visualize in a dashboard as a bar chart showing the average parking duration for each floor. | Juan |
| BQ-USERS | What percentage of registered users have at least one entry record in the parking lot? | Query the vehicle_records collection filtering only type = "entry" records, using the ownerEmail attribute to count unique users who have visited the parking. Cross-reference with the total number of users in the users collection. Visualize in a dashboard as a donut chart showing the percentage of users who have used the parking versus those who have never visited. | Juan |
                                                                                                                                                                 
  ---                                                               
                                                                                                                                                                 
  ## c. Eventual Connectivity Strategy                                                                                                            
                                                                                                                                                                 
  ### In-Memory Cache + Offline Graceful Degradation — Juan

Implemented an in-memory caching strategy inside OccupancyRepository using the Singleton pattern to ensure a single shared cache instance across the entire app. The cache stores the last successful AI prediction returned by Claude, along with the hour it was generated for and the timestamp of when it was obtained. Before making any API call, the system validates three conditions: whether a cached prediction exists, whether it matches the requested hour, and whether it was obtained less than 30 minutes ago.

When offline, the app skips the Claude API call entirely and falls back to the cached prediction stored in memory from the last successful connection. No error is thrown to the user — instead, the last known prediction is served instantly, preserving a smooth and uninterrupted experience.

Cache flow: User opens HomeScreen → predictWithAI() called → isCacheValid() check → Cache hit: return cached OccupancyPrediction instantly → Cache miss or offline: attempt Claude API call → On success: update cache → On failure/offline: serve last cached prediction if available

  ### Two protected views — Juan:

  | View | What happens offline |
  | OccupancyPredictorCard | Skips Claude API call. Shows last cached prediction with availability percentage, recommended time, confidence and AI reasoning. Cache valid for 30 minutes. |
  | HomeScreen - OccupancyPredictor | If no cache exists and device is offline, card shows "No Data Prediction Available" message instead of crashing or showing a broken state. |

  *(teammate 2 strategy here)* — [Teammate Name]                                                                                                                   
  *(teammate 3 strategy here)* — [Teammate Name]
                                                                                                                                                              
  ---                                                               
                                                  
  ## d. Local Storage Strategy       

  *(teammate caching strategy here)* — [Teammate Name]                                                                                
                                                                                                                                                                 
  ---                                                                                                                                                            
                                                                                                                                                                 
  ## e. Multi-threading Strategy   

  *(teammate caching strategy here)* — [Teammate Name]                                 
                                                                                                                                                                                              
  ---                                                                                                                                                            
                                                                                                                                                                 
  ## f. Caching Strategy                                            
                                                     
  ### In-Memory Prediction Cache via OccupancyRepository Singleton — Juan

OccupancyRepository.kt is a Singleton backed by three in-memory variables: cachedPrediction, cacheTimestamp, and cachedHour. The Singleton pattern was chosen over a plain instance because it guarantees a single shared cache across all OccupancyPredictorViewModel instances — without it, each ViewModel would create its own repository with an empty cache, making the strategy completely ineffective.
Cache entries store the full OccupancyPrediction object returned by Claude, including predicted availability percentage, confidence, recommended time, and AI reasoning, along with the hour it was generated for and the exact millisecond it was cached.
Cache validation is handled by isCacheValid(), which enforces three simultaneous conditions:

**hasData — a prediction exists in memory**

**isSameHour** — the cached prediction matches the requested hour

**isNotExpired** — less than 30 minutes have elapsed since caching

Cache is filled in one moment:

**First successful Claude API call** — immediately after parsing Claude's JSON response, the prediction is written to the three cache variables before being returned to the ViewModel

When a cache hit occurs, the entire Firebase data fetching pipeline and Claude API call are bypassed entirely — no network requests, no coroutine overhead, instant response.

**Key Technical Decisions:**

**Singleton over instance:** Chosen to guarantee a single shared cache state across the app lifecycle. Without this, multiple ViewModel instances would each hold their own empty cache, defeating the purpose of the strategy entirely.

**Time-based expiration (30 min):** Chosen because AI predictions for a specific hour remain reasonably accurate within a 30-minute window. This balances prediction freshness with API cost reduction — avoiding redundant calls while ensuring the data doesn't become stale.

**Hour-based invalidation:** Beyond time expiration, the cache is also invalidated when the target hour changes. This ensures that as the clock advances, Claude is always consulted for the new hour rather than serving a prediction from a previous one.

**Thread Safety:** The Singleton is initialized using Kotlin's @Volatile annotation combined with a synchronized block, ensuring that even under concurrent access from multiple coroutines, only one instance is ever created and the cache variables are safely shared.                                                                                                          
                                                                    
  ---                                             


