#### Endpoint:
  - **/v1/athletes/{athleteId}/notes/{noteId}**
  - HTTP Method: **PUT**
  - Description: Update an athlete's calendar note
  - Required Scope: **notes:write**
  - Input:
    - Athlete Id. Required.
    - Note Id. Required

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/123456/notes/111

Production:
https://api.trainingpeaks.com/v1/athletes/123456/notes/111
```
## Request

```json
{
  "Id": "111",
  "AthleteId": "123456",
  "Title": "Rest Day (UPDATED)",
  "Description": "Take it easy and get lots of rest before the big race. Remember to drink lots of fluid throughout the day!",
  "NoteDate": "2026-09-15"
}
```

_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_