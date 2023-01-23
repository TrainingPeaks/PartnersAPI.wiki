Adds a post-activity comment to an athlete's workout.

* Resource endpoint: **/v2/workouts/{athleteId}/id/{workoutId}/comment**
* HTTP Method: **POST**  
* OAuth Scope Required: **workouts:details**  
* Input:  
    * AthleteId: Required  
    * WorkoutId: Required 
    * Comment (POST body): Required 

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v2/workouts/54321/id/123456789/comment

Production:
https://api.trainingpeaks.com/v2/workouts/54321/id/123456789/comment
```

Example POST body:
```json
{
   "Value": "Great workout"
}
```

Returns: No Content (204)
