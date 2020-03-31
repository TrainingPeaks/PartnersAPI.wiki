Allows a coach or athlete to alter any future workouts that are not completed on an athlete’s calendar.

* Resource endpoint: **/v1/workouts/plan/{id}**
* HTTP Method: **PUT**
* OAuth Scope Required: **workouts:plan**
* Input:
  * [Workout Object](Workouts-Object)
    * The endpoint expects a full workout object; any missing or null fields will be overwritten as null. 
    * The athlete id:  Required.
    * The workout day: Required.
      * The workout day cannot be more than 7 days in the past or more than a year in the future.
    * The workout type: Required.
      * valid types: swim, bike, run, x-train, mtb, strength, xc-ski, rowing, walk, other
    
Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/workouts/plan/{id}

Production:
https://api.trainingpeaks.com/v1/workouts/plan/{id}
```

Example of how to format your data.

``` json
{
   "AthleteId": "134129",
   "Title": "Example Plan",
   "WorkoutDay": "2017-06-26T12:40:13-06:00",
   "TotalTimePlanned": "1",
   "WorkoutType": "run"
}
```
