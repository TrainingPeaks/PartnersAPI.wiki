#### Endpoint:
* Resource endpoint: **/v1/workouts/{athleteId}/{start date}/{end date}**
* HTTP Method: **GET**
* OAuth Scope Required: **workouts:read**
* Input:
  - Athlete ID. Required
  - Start date in local time. Required.
  - End date in local time. Required.
* Optional Query String Parameters:
   - includeDescription={bool}
      - Include the workout Description

*Note: The end date can not be more than 365 days in the future; and the delta between the start date and end data can not be more than 45 days.*

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/workouts/123456/2017-01-01/2017-01-04

Production:
https://api.trainingpeaks.com/v1/workouts/123456/2017-01-01/2017-01-04
```

Returns:

An array of workouts, see the [Workouts](Workouts-Object) object for a complete list of properties

Example:
```json
[
  {
     "Distance": 100000,
     "Id": 139283664,
     "StartTime": "2014-04-15T12:57:59",
     "TotalTime": 1.25,
     "WorkoutType": "Bike"
  }
]
```