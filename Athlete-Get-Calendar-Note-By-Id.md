#### Endpoint:
  - **/v1/athletes/{athleteId}/notes/{noteId}**
  - HTTP Method: **GET**
  - Description: Query for an athlete's calendar note
  - Required Scope: **notes:read**
  - Input:
    - Athlete Id. Required.
    - Note Id. Required.

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/123456/notes/111

Production:
https://api.trainingpeaks.com/v1/athletes/123456/notes/111
```
## Response
Returns: An athlete’s calendar note
```json
{
  "Id": 111,
  "Title": "Rest Day",
  "Description": "Take it easy and get lots of rest before the big race.",
  "NoteDate": "2026-09-15T00:00:00",
  "CreatedDate": "2026-09-15T22:07:02.007",
  "ModifiedDate": "2026-09-15T22:07:02.007",
  "AthleteId": 123456
}
```


_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_