#### Endpoint:
  - **/v1/athletes/{athleteId}/notes**
  - HTTP Method: **GET**
  - Description: Query for an athlete's calendar notes
  - Required Scope: **notes:read**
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
https://api.sandbox.trainingpeaks.com/v1/athletes/123456/notes?startDate=2026-09-01&endDate=2026-09-30&pageSize=100&page=0

Production:
https://api.trainingpeaks.com/v1/athletes/123456/notes?startDate=2026-09-01&endDate=2026-09-30&pageSize=100&page=0
```
## Response
Returns: An athlete’s calendar notes
```json
[
  {
    "Id": 111,
    "Title": "Rest Day",
    "Description": "Take it easy and get lots of rest before the big race.",
    "NoteDate": "2026-09-15T00:00:00",
    "CreatedDate": "2026-09-15T22:07:02.007",
    "ModifiedDate": "2026-09-15T22:07:02.007",
    "AthleteId": 123456
  },
  {
    "Id": 110,
    "Title": "Zone 2 Run",
    "Description": "3 miles easy pace, Zone 2",
    "NoteDate": "2026-09-14T00:00:00",
    "CreatedDate": "2026-09-14T20:17:02.007",
    "ModifiedDate": "2026-09-14T20:17:02.007",
    "AthleteId": 123456
  }
]
```


_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_