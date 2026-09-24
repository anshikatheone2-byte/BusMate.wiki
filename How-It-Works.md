 How It Works
 
```mermaid
flowchart LR
    A[Data Collection] --> B[Route Matching] --> C[Noise Filtering] --> D[Bus Detection] --> E[ETA Prediction] --> F[User Dashboard]
```
 
| Step | Stage | Description |
|---|---|---|
| 1 | **Data Collection** | Passengers' phones share anonymous location, speed and direction data. |
| 2 | **Route Matching** | Movement is matched against predefined bus routes to spot potential buses. |
| 3 | **Noise Filtering** | Speed/route-adherence analysis filters out walking, waiting or nearby-vehicle signals. |
| 4 | **Bus Detection** | Users moving together on the same route are clustered to confirm the actual bus. |
| 5 | **ETA Prediction** | The system calculates current location and estimated arrival time. |
| 6 | **User Dashboard** | Passengers see live location, ETA and route info in the app. |
 
## Feasibility
 
- Uses smartphones, so no new bus hardware
- Cloud backend, so it scales
- Testable with simulated passenger data
- Accessible development tools
- Low battery usage
---