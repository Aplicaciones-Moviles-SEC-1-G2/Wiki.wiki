MICRO-OPTIMIZATIONS [JUAN DAVID]

DEFINITION OF SCENARIOS
Scenarios — ParkingStats Feature
Scenario 1 — First open with network connection
The user opens the app, navigates to Profile, and taps "My Parking Stats" for the first time. The LRU cache is cold and DataStore has no previous sync. The app fetches all vehicleRecords from Firestore, computes the stats across the 3 coroutines, saves to DataStore + JSON file, populates the LRU, and renders the full dashboard with KPI cards, insights, and the bar chart.
Scenario 2 — Repeat open within cache TTL (1 hour)
The user navigates back to Profile and reopens "My Parking Stats" within the same session (less than 1 hour after the first open). The LRU cache has a valid hit. The stats are shown instantly from memory without any Firestore call or disk read.
Scenario 3 — Cold start after app restart (network available)
The user force-closes the app and reopens it. The LRU cache is cleared. DataStore has a valid timestamp (less than 1 hour old) and the JSON file exists. The app reads the metadata from DataStore and the stats from the JSON file, shows the data immediately, and populates the LRU for the session.
Scenario 4 — Open in airplane mode with cached data
The user activates airplane mode and opens "My Parking Stats". The LRU is cold (new session) but the JSON file exists from a previous session. The OfflineBanner is shown. Stats are served from the JSON file. No Firestore call is attempted — withTimeoutOrNull(5_000L) catches the timeout and the catch block serves the file.
Scenario 5 — Open in airplane mode with no cached data
The user opens "My Parking Stats" for the very first time with no network connection. LRU, DataStore, and JSON file are all empty. After 5 seconds the Firestore timeout fires, the catch block finds no file, and the error state is displayed.

Scenarios — CostBreakdown Feature
Scenario 1 — First open with network connection
The user opens the app, navigates to Profile, and taps "Cost Breakdown" for the first time. The LRU cache is cold. The app fetches all vehicleRecords from Firestore, computes costs across the 3 coroutines (all-time spent, avg per session, daily cap %, monthly spending, avg cost by day), stores the result in the LRU cache, and renders the full breakdown with KPI cards, the monthly bar, and the weekly cost chart.
Scenario 2 — Repeat open within cache TTL (30 minutes)
The user navigates back to Profile and reopens "Cost Breakdown" within 30 minutes. The LRU cache has a valid hit. The breakdown is shown instantly from memory. No Firestore call or computation is made.
Scenario 3 — Repeat open after cache expiry (more than 30 minutes)
The user reopens "Cost Breakdown" after more than 30 minutes. The LRU entry is found but its TTL has expired — CostBreakdownCache.get() removes it and returns null. The app goes back to Firestore, recomputes, updates the LRU, and re-renders the UI with fresh data.
Scenario 4 — Open in airplane mode with cached data
The user activates airplane mode and opens "Cost Breakdown". If the LRU still has a valid entry (within 30 min TTL), the data appears instantly from memory and the OfflineBanner is shown. If the LRU is cold, withTimeoutOrNull(5_000L) catches the Firestore timeout after 5 seconds and the error state is shown with the OfflineBanner.
Scenario 5 — Open in airplane mode with no cached data
The user opens "Cost Breakdown" for the first time with no network. LRU is empty. After 5 seconds the timeout fires and the error state is displayed with the OfflineBanner.