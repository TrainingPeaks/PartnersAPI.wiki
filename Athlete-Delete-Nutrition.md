#### Endpoint:
  - **/v1/athletes/{athleteId}/nutrition/{nutritionId}**
  - HTTP Method: **DELETE**
  - Required Scope: **nutrition:write**
  - Input:
    - Athlete Id. Required.
    - Nutrition Id. Required.


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/123456/nutrition/111

Production:
https://api.trainingpeaks.com/v1/athletes/123456/nutrition/111
```

## Response
```
202 - Accepted
```

_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_