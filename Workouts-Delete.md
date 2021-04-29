Allows an athlete to delete any future workout that is not completed from their calendar.

* Resource endpoint: **/v1/workouts/id/{id}**
* HTTP Method: **DELETE**
* OAuth Scope Required: **workouts:read AND workouts:plan**
* Input:
    * The workout id: Required.
    
Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/workouts/id/{id}

Production:
https://api.trainingpeaks.com/v1/workouts/id/{id}
```

Returns a status code of 200 and true if successful. 