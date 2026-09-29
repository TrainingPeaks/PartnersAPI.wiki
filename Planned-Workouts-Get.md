#### Endpoint:
  - **/v1/workouts/plan**
  - HTTP Method: **GET**
  - Description: Query for an athlete's planned workouts 
  - Required Scope: **workouts:plan**
  - Input:
    - Athlete Id. Required.
  - Query String parameters:
    - Start date in local time. 
    - End date in local time.
    - pageSize: (int) number of results to return per request. Max 100.
    - page: (int) zero based index for paging. 

    - Note:
        - *Date range cannot exceed more than 45 days*
        - *Start date cannot be more than 7 days in the past*
        - *End date cannot be more than 365 days in the future*

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/workouts/plan?athleteId=123456&startDate=2026-09-01&endDate=2026-09-30&pageSize=100&page=0

Production:
https://api.trainingpeaks.com/v1/workouts/plan?athleteId=123456&startDate=2026-09-01&endDate=2026-09-30&pageSize=100&page=0
```
## Response
Returns: An athlete's workouts (includes workout structure if it exists)
```json
{
  "AthleteId": "123456",
  "Title": "Example Plan",
  "WorkoutDay": "2026-09-15",
  "TotalTimePlanned": "1",
  "WorkoutType": "run",
  "Structure": "[ { \"IntensityClass\": \"WarmUp\", \"Name\": \"Warm up\", \"Length\": { \"Unit\": \"Second\", \"Value\": 600 }, \"Type\": \"Step\", \"IntensityTarget\": { \"Unit\": \"PercentOfThresholdHr\", \"Value\": 75, \"MinValue\": 70, \"MaxValue\": 80 } }, { \"IntensityClass\": \"Active\", \"Name\": \"Active\", \"Length\": { \"Unit\": \"Second\", \"Value\": 2095 }, \"Type\": \"Step\", \"IntensityTarget\": { \"Unit\": \"PercentOfThresholdHr\", \"Value\": 90, \"MinValue\": 80, \"MaxValue\": 100 } }, { \"Type\": \"Repetition\", \"Length\": { \"Unit\": \"Repetition\", \"Value\": 3 }, \"Steps\": [ { \"IntensityClass\": \"Active\", \"Name\": \"Hard\", \"Length\": { \"Unit\": \"Second\", \"Value\": 60 }, \"Type\": \"Step\", \"IntensityTarget\": { \"Unit\": \"PercentOfThresholdHr\", \"Value\": 115 }, \"CadenceTarget\": { \"Unit\": \"rpm\", \"MinValue\": 70,            \"MaxValue\": 80 } }, { \"IntensityClass\": \"Rest\", \"Name\": \"Easy\", \"Length\": { \"Unit\": \"Second\", \"Value\": 60 }, \"Type\": \"Step\",          \"IntensityTarget\": { \"Unit\": \"PercentOfThresholdHr\", \"Value\": 70 } } ] }, { \"IntensityClass\": \"CoolDown\", \"Name\": \"Cool Down\",      \"Length\": { \"Unit\": \"Second\", \"Value\": 600 }, \"Type\": \"Step\", \"IntensityTarget\": { \"Unit\": \"PercentOfThresholdHr\", \"Value\": 75 },      \"OpenDuration\": true }]"
}
```

See the [Workout](Workouts-Object) Object for more detail

_Note: This endpoint requires [Premium features](https://github.com/TrainingPeaks/PartnersAPI/wiki/Premium-vs-Basic-Athlete). (Athletes with trial subscription to premium features are excluded.)_