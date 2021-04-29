Allows a coach to delete any future workout that is not completed from an athlete's calendar.

* Resource endpoint: **/v1/workouts/{athleteId}/id/{id}**
* HTTP Method: **DELETE**
* OAuth Scope Required: **workouts:read AND workouts:plan**
* Input:
    * Athlete id: Required. 
    * Workout id: Required.
    
Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/workouts/{athleteId}/id/{id}

Production:
https://api.trainingpeaks.com/v1/workouts/{athleteId}/id/{id}
```

Returns a status code of 200 and true if successful. 