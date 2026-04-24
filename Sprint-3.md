## Connectivity Scenarios - iOS team 

| Feature | Scenario | Expected Response (UX/System) |
|--------|---------|------------------------------|
| Authentication | Login attempt while offline. | Display: "Offline Mode: Using last saved session." Allow entry via Biometrics (FaceID/TouchID) if a local profile cache exists. |
| Vehicle Management | User adds a new car while offline. | Immediately update the local ArrayMap. Queue the Firestore sync in a PendingActions list. Display a "Syncing/Offline" icon on the car card. |
| Map & Navigation | Signal loss during transit to the SD Building. | Retain the last calculated route. If map tiles fail to load, switch to a compass-based UI with text-based directions using the last known coordinates. |
| Spot Occupancy | User marks a spot as "Occupied" but the network fails. | Mark the spot as "Pending Confirmation" locally. Notify the user: "Your reservation will sync once connection is restored." |
| Spot Reservation (User) | User taps a spot to reserve while offline. | Mark the spot locally as "Pending Sync." Add action to PendingActionsQueue. Show an orange badge on Dashboard with pending count. Auto-sync when connection is restored. |
| Real-Time Monitor | Parking availability data cannot be fetched. | Display: "Data from [Timestamp]." Disable the "Live" badge and show a warning that availability might not be up to date. |
| AI Recommendations | User requests a Gemini tip while offline. | Provide a "Bento box" of pre-loaded static tips (e.g., "General Parking Tips") instead of attempting a live SDK call. |
| Manager: Traffic Flow | Manager registers an entry/exit in a basement with no signal. | Record the event with a local timestamp. Add the record to a "Pending Sync Queue" so data syncs when there is connection. |
| Vehicle Entry/Exit (Manager) | Manager registers entry/exit with no signal. | Queue action in PendingActionsQueue (FileManager JSON). Timestamp locally. On reconnect, syncPendingActions() replays actions to Firestore in order. |
| Profile Cache | First-time app open with no internet connection. | Show ContentUnavailableView: "Initial connection required to set up your profile." |