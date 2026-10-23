#### Endpoint:
  - **/v1/athletes/{athleteId}/notes/{noteId}**
  - HTTP Method: **DELETE**
  - Description: Delete an athlete's calendar note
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
## Response

- 204 No Content




_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_