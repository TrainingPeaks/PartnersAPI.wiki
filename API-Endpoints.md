## Information and Status
* [**GET** v1/info/version](Info-Version)

## Athletes
* [**GET** v1/athlete/profile](Athlete-Get-Profile)
* [**GET** v1/athlete/zones](Athlete-Get-Zones)
* [**GET** v1/athlete/zones/{zone type}](Athlete-Get-Zones-by-Type)

## Coaches
* [**GET** v1/coach/athletes](Coach-Get-Athletes)
* [**GET** v1/coach/athletes/zones](Coach-Get-Athlete-Zones)
* [**GET** v1/coach/athletes/zones/{zone type}](Coach-Get-Athlete-Zones-by-Type)
* [**GET** v1/coach/assistants](Coach-Get-Assistants)
* [**GET** v1/coach/assistants/{assistant id}](Coach-Get-Assistant)
* [**GET** v1/coach/assistants/{assistant id}/athletes](Coach-Get-Assistant-Athletes)
* [**GET** v1/coach/profile](Coach-Get-Profile)

## File
* [**POST** v1/file](File-Upload)

## Metrics
* [**GET** v1/metrics/{metric id}](Metrics-Get)
* [**GET** v1/metrics/{start date}/{end date}](Metrics-Get-By-Date-Range)
* [**GET** v1/metrics/{athlete id}/{start date}/{end date}](Metrics-Get-Athlete-Metrics)
* [**POST** v1/metrics](Metrics-Create)

## Workouts
* [**GET** v1/workouts/{start date}/{end date}](Workouts-Get)
* [**GET** v1/workouts/{athlete id}/{start date}/{end date}](Workouts-Get-Athlete-Workouts)
* [**GET** v1/workouts/changed?date={date}](Workouts-Get-Changed)
* [**GET** v1/workouts/{athlete id}/changed?date={date}](Workouts-Get-Changed-For-Athlete)
* [**GET** v1/workouts/wod/{date}](Workout-Of-The-Day-Get)
* [**GET** v1/workouts/wod/file/{workout id}/?format={file format}](Workout-Of-The-Day-Structured-Workout-File)
* [**POST** v1/workouts/plan](Workouts-Create)
* [**PUT** v1/workouts/plan/{id}](Workouts-Update)
* [**GET** v1/workouts/id/{id}](Workouts-Get-By-Id)
* [**DELETE** v1/workouts/id/{id}](Workouts-Delete)
* [**GET** v1/workouts/{athlete id}/id/{id}](Workouts-Get-Athlete-Workouts-By-Id)
* [**DELETE** v1/workouts/{athlete id}/id/{id}](Workouts-Delete-Athlete-Workouts-By-Id)
* [**GET** v1/workouts/id/{id}/meanmaxes](Workouts-Get-Mean-Max-Data)
* [**GET** v1/workouts/{athlete id}/id/{id}/meanmaxes](Workouts-Get-Athlete-Mean-Max-Data)
* [**GET** v1/workouts/id/{id}/timeinzones](Workouts-Get-Time-in-Zones)
* [**GET** v1/workouts/{athlete id}/id/{id}/timeinzones](Workouts-Get-Athlete-Time-in-Zones)
* [**GET** v1/workouts/id/{id}/details](Workouts-Get-Details)
* [**GET** v1/workouts/{athlete id}/id/{id}/details](Workouts-Get-Athlete-Details)

## Events
* [**GET** v1/events/next](Event-Get-Next)
* [**GET** v1/events/{date}](Event-Get-By-Date)
* [**POST** v1/events](Event-Create)

## SCOPES
Note: Scopes are not inclusive. For example `workouts:details` does not imply or include `workouts:read`

* athlete:profile
  * [**GET** v1/athlete/profile](Athlete-Get-profile)
  * [**GET** v1/athlete/zones](Athlete-Get-Zones)
  * [**GET** v1/athlete/zones/{zone type}](Athlete-Get-Zones-by-Type)
* coach:athletes
  * [**GET** v1/coach/athletes](Coach-Get-Athletes)
  * [**GET** v1/coach/athletes/zones](Coach-Get-Athlete-Zones)
  * [**GET** v1/coach/athletes/zones/{zone type}](Coach-Get-Athlete-Zones-by-Type)
  * [**GET** v1/coach/assistants](Coach-Get-Assistants)
  * [**GET** v1/coach/assistants/{assistant id}](Coach-Get-Assistant)
  * [**GET** v1/coach/assistants/{assistant id}/athletes](Coach-Get-Assistant-Athletes)
  * [**GET** v1/coach/profile](Coach-Get-Profile)
* events:write
  * [**POST** v1/events](Event-Create)
* events:read
  * [**GET** v1/events/next](Event-Get-Next)
  * [**GET** v1/events/{date}](Event-Get-By-Date)
* file:write
  * [**POST** v1/file](File-Upload)
* metrics:read
  * [**GET** v1/metrics/{metric id}](Metrics-Get)
  * [**GET** v1/metrics/{start date}/{end date}](Metrics-Get-By-Date-Range)
  * [**GET** v1/metrics/{athlete id}/{start date}/{end date}](Metrics-Get-Athlete-Metrics)
* metrics:write
  * [**POST** v1/metrics](Metrics-Create)
* workouts:plan
  * [**POST** v1/workouts/plan](Workouts-Create)
  * [**PUT** v1/workouts/plan/{id}](Workouts-Update)
  * [**DELETE** v1/workouts/id/{id}](Workouts-Delete)
  * [**DELETE** v1/workouts/{athlete id}/id/{id}](Workouts-Delete-Athlete-Workouts-By-Id)
* workouts:read
  * [**GET** v1/workouts/{athlete id}/{start date}/{end date}](Workouts-Get-Athlete-Workouts)
  * [**GET** v1/workouts/{start date}/{end date}](Workouts-Get)
  * [**GET** v1/workouts/changed?date={date}](Workouts-Get-Changed)
  * [**GET** v1/workouts/{athlete id}/changed?date={date}](Workouts-Get-Changed-For-Athlete)
  * [**GET** v1/workouts/id/{id}](Workouts-Get-By-Id)
  * [**GET** v1/workouts/{athlete id}/id/{id}](Workouts-Get-Athlete-Workouts-By-Id)
  * [**GET** v1/workouts/id/{id}/meanmaxes](Workouts-Get-Mean-Max-Data)
  * [**GET** v1/workouts/{athlete id}/id/{id}/meanmaxes](Workouts-Get-Athlete-Mean-Max-Data)
  * [**GET** v1/workouts/id/{id}/timeinzones](Workouts-Get-Time-in-Zones)
  * [**GET** v1/workouts/{athlete id}/id/{id}/timeinzones](Workouts-Get-Athlete-Time-in-Zones)
* workouts:wod
  * [**GET** v1/workouts/wod/{date}](Workout-Of-The-Day-Get)
  * [**GET** v1/workouts/wod/file/{workout id}/?format={file format}](Workout-Of-The-Day-Structured-Workout-File)
* workouts:details
  * [**GET** v1/workouts/id/{id}/details](Workouts-Get-Details)
  * [**GET** v1/workouts/{athlete id}/id/{id}/details](Workouts-Get-Athlete-Details)

## Objects
* [**Events**](Event-Object)
* [**Metrics**](Metrics-Object)
* [**Workouts**](Workouts-Object)
