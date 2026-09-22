#### Endpoint:
  - **/v1/athletes/{athleteId}/availability**
  - HTTP Method: **GET**
  - Description: Query for an athlete's availability
  - Required Scope: **athlete-availability:read**
  - Input:
    - Athlete Id. Required.
  - Query String parameters:
    - Start date in local time. 
    - End date in local time. 
      - *Note: Date range cannot exceed more than 365 days*
    - pageSize: (int) number of results to return per request. Max 100.
    - page: (int) zero based index for paging. 

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/123456/availability?startDate=2026-09-01&endDate=2026-09-30&pageSize=100&page=0

Production:
https://api.trainingpeaks.com/v1/athletes/123456/availability?startDate=2026-09-01&endDate=2026-09-30&pageSize=100&page=0
```
## Response
Returns: An athlete’s availability
```json
 {
  "LimitedAvailability": false,
  "Id": 1,
  "PersonId": 123456,
  "StartDate": "2026-09-22T00:00:00",
  "EndDate": "2026-09-24T00:00:00",
  "Type": 1,
  "Description": "I have a fever",
  "Reason": "Sick",
  "AvailableSportTypes": []
}
```

Availability Type:
```
Unavailable = 1
Limited = 2
```

Available Sport Types:
```
Swim = 1
Bike = 2
Run = 3
Brick = 4
Crosstrain = 5
Mountain Bike = 8
```

_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_