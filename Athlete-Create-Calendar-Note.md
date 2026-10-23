#### Endpoint:
  - **/v1/athletes/{athleteId}/notes**
  - HTTP Method: **POST**
  - Description: Create a calendar note for an athlete
  - Required Scope: **notes:write**
  - Input:
    - Athlete Id. Required.

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/123456/notes

Production:
https://api.trainingpeaks.com/v1/athletes/123456/notes
```
## Request

```json
{
  "AthleteId": "123456",
  "Title": "Rest Day",
  "Description": "Take it easy and get lots of rest before the big race.",
  "NoteDate": "2026-09-15"
}
```


_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_