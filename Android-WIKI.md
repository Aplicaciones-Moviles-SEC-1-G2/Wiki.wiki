

## Connectivity Scenarios and other items for the  iOS team 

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
                                                                                                                                                                 
  *(teammate 1 strategy here)* — [Teammate Name]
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
                                                     
  *(teammate caching strategy here)* — [Teammate Name]                                                                                                           
                                                                    
  ---                                             


