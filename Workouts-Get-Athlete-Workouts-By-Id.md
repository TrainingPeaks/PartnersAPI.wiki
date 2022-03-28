Workouts

Returns a workout object from an athlete’s calendar. 

* Resource endpoint: /v2/workouts/{athleteId}/id/{id}
* HTTP Method: GET
* OAuth Scope Required: workouts:read
* Input:
  - Athlete Id. Required
  - Id. Required.
* Optional Query String Parameters:
   - includeDescription={bool}
      - Include the workout Description

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v2/workouts/54321/id/123456789

Production:
https://api.trainingpeaks.com/v2/workouts/54321/id/123456789
```

Returns:

A workout object, see the [Workouts](Workouts-Object) object for a complete list of properties

Example:
```json
[
  {
     "Distance": 100000,
     "Id": 123456789,
     "StartTime": "2014-04-15T12:57:59",
     "TotalTime": 1.25,
     "WorkoutType": "Bike"
  }
]
```