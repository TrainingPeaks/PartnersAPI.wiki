## Information and Status
* [**GET** v1/info/version](Info-Version)

## Athletes
* [**GET** v1/athlete/profile](Athlete-Get-Profile) 
* [**GET** v1/athlete/profile/zones](Athlete-Get-Zones) <!-- `Deprecated` -->
* [**GET** v1/athlete/profile/zones/{zone type}](Athlete-Get-Zones-by-Type) <!-- `Deprecated` -->

## Availability
* [**GET** v1/athletes/{athleteId:int}/availability](Athlete-Get-Availability)

## Calendar Notes
* [**GET** v1/athletes/{athleteId:int}/notes](Athlete-Get-Calendar-Notes)
* [**GET** v1/athletes/{athleteId:int}/notes/{noteId:int}](Athlete-Get-Calendar-Note-By-Id)
* [**POST** v1/athletes/{athleteId:int}/notes](Athlete-Create-Calendar-Note)
* [**PUT** v1/athletes/{athleteId:int}/notes/{noteId:int}](Athlete-Update-Calendar-Note)
* [**DELETE** v1/athletes/{athleteId:int}/notes/{noteId:int}](Athlete-Delete-Calendar-Note)

## Coaches
* [**GET** v1/coach/athletes](Coach-Get-Athletes)
* [**GET** v1/coach/athletes/{athleteId:int}/zones](Coach-Get-Athlete-Zones) <!-- `Deprecated` -->
* [**GET** v1/coach/athletes/{athleteId:int}/zones/{zone type}](Coach-Get-Athlete-Zones-by-Type) <!-- `Deprecated` -->
* [**GET** v1/coach/assistants](Coach-Get-Assistants)
* [**GET** v1/coach/assistants/{assistant id}](Coach-Get-Assistant)
* [**GET** v1/coach/assistants/{assistant id}/athletes](Coach-Get-Assistant-Athletes)
* [**GET** v1/coach/profile](Coach-Get-Profile)

## File
* [**POST** v3/file](File-Upload)
* [**POST** v4/file](V4-File-Upload)

## Metrics
* [**GET** v2/metrics/{start date}/{end date}](v2-Metrics-Get-By-Date-Range)
* [**GET** v2/metrics/{athlete id}/{start date}/{end date}](v2-Metrics-Get-Athlete-Metrics)
* [**POST** v2/metrics](v2-Metrics-Create)

## Nutrition
* [**GET** v1/athletes/{athlete id}/nutrition](Athlete-Get-Nutrition)
* [**POST** v1/athletes/{athlete id}/nutrition](Athlete-Post-Nutrition)
* [**PUT** v1/athletes/{athlete id}/nutrition/{nutrition id}](Athlete-Put-Nutrition) 
* [**DELETE** v1/athletes/{athlete id}/nutrition/{nutrition id}](Athlete-Delete-Nutrition) 

<!-- ## Plans
* [**GET** v1/athletes/{athlete id}/applied-plans?date={date}](Athlete-Get-Applied-Plans)
* [**POST** v1/athletes/{athlete id}/applied-plans](Athlete-Post-Applied-Plans)
* [**DELETE** v1/athletes/{athlete id}/applied-plans/{applied plan id}](Athlete-Delete-Applied-Plans) -->

## Workouts
* [**GET** v2/workouts/{start date}/{end date}](Workouts-Get)
* [**GET** v2/workouts/{athlete id}/{start date}/{end date}](Workouts-Get-Athlete-Workouts)
* [**GET** v2/workouts/changed?date={date}](Workouts-Get-Changed)
* [**GET** v2/workouts/{athlete id}/changed?date={date}](Workouts-Get-Changed-For-Athlete)
* [**GET** v2/workouts/wod/{date}](Workout-Of-The-Day-Get)
* [**GET** v2/workouts/wod/file/{workout id}/?format={file format}](Workout-Of-The-Day-Structured-Workout-File)
* [**GET** v2/workouts/plan](Planned-Workouts-Get)
* [**POST** v2/workouts/plan](Workouts-Create)
* [**PUT** v2/workouts/plan/{id}](Workouts-Update)
* [**GET** v2/workouts/id/{id}](Workouts-Get-By-Id)
* [**DELETE** v2/workouts/id/{id}](Workouts-Delete)
* [**GET** v2/workouts/{athlete id}/id/{id}](Workouts-Get-Athlete-Workouts-By-Id)
* [**DELETE** v2/workouts/{athlete id}/id/{id}](Workouts-Delete-Athlete-Workouts-By-Id)
* [**GET** v2/workouts/id/{id}/meanmaxes](Workouts-Get-Mean-Max-Data)
* [**GET** v2/workouts/{athlete id}/id/{id}/meanmaxes](Workouts-Get-Athlete-Mean-Max-Data)
* [**GET** v2/workouts/id/{id}/timeinzones](Workouts-Get-Time-in-Zones)
* [**GET** v2/workouts/{athlete id}/id/{id}/timeinzones](Workouts-Get-Athlete-Time-in-Zones)
* [**GET** v2/workouts/id/{id}/details](Workouts-Get-Details)
* [**GET** v2/workouts/{athlete id}/id/{id}/details](Workouts-Get-Athlete-Details)
* [**POST** v2/workouts/{athleteId}/id/{workoutId}/comment](Post-Workout-Comment-Create)
* [**GET** v2/athletes/{athleteId}/strength-workouts](Strength-Workouts-Get)

## Webhooks `Early Access`
* [**POST** v1/webhook/subscriptions](Webhook-Create-Subscription)
* [**GET** v1/webhook/subscriptions](Webhook-Get-Subscriptions)
* [**PUT** v1/webhook/subscriptions/{subscription-id}](Webhook-Update-Subscription)
* [**DELETE** v1/webhook/subscriptions/{subscription-id}](Webhook-Delete-Subscription)

## Events
* [**GET** v2/events/next](Event-Get-Next)
* [**GET** v2/events/{date}](Event-Get-By-Date)
* [**POST** v2/events](Event-Create)

## Routes
* [**GET** v2/athlete/{athlete-id}/routes](Routes-Get)
* [**POST** v2/athlete/{athlete-id}/routes](Routes-Post)

<!-- ## Zones
* [**GET** v1/coach/{coach id}/zones/calculators](Coach-Get-Calculators)
* [**GET** v1/athletes/{athlete id}/zones/heartrate](Athlete-Get-Heart-Rate-Zones)
* [**GET** v1/athletes/{athlete id}/zones/power](Athlete-Get-Power-Zones)
* [**GET** v1/athletes/{athlete id}/zones/speed](Athlete-Get-Speed-Zones)
* [**PUT** v1/athletes/{athlete id}/zones/heartrate](Athlete-Put-Heart-Rate-Zones)
* [**PUT** v1/athletes/{athlete id}/zones/power](Athlete-Put-Power-Zones)
* [**PUT** v1/athletes/{athlete id}/zones/speed](Athlete-Put-Speed-Zones) -->

## SCOPES
Note: Scopes are not inclusive. For example `workouts:details` does not imply or include `workouts:read`

<!-- * applied-plans:read
  * [**GET** {v1/athletes/{athlete id}/applied-plans?date={date}](Athlete-Get-Applied-Plans)
* applied-plans:write
  * [**POST** {v1/athletes/{athlete id}/applied-plans](Athlete-Post-Applied-Plans)
  * [**DELETE** {v1/athletes/{athlete id}/applied-plans/{applied plan id}](Athlete-Delete-Applied-Plans) -->
* athlete:profile
  * [**GET** v1/athlete/profile](Athlete-Get-profile)
  * [**GET** v1/athlete/profile/zones](Athlete-Get-Zones) <!-- `Deprecated` -->
  * [**GET** v1/athlete/profile/zones/{zone type}](Athlete-Get-Zones-by-Type) <!-- `Deprecated` -->
* athlete-availability:read
  * [**GET** v1/athletes/{athleteId:int}/availability](Athlete-Get-Availability)
* coach:athletes
  * [**GET** v1/coach/athletes](Coach-Get-Athletes)
  * [**GET** v1/coach/athletes/{athleteId:int}/zones](Coach-Get-Athlete-Zones) <!-- `Deprecated` -->
  * [**GET** v1/coach/athletes/{athleteId:int}/zones/{zone type}](Coach-Get-Athlete-Zones-by-Type) <!-- `Deprecated` -->
  * [**GET** v1/coach/assistants](Coach-Get-Assistants)
  * [**GET** v1/coach/assistants/{assistant id}](Coach-Get-Assistant)
  * [**GET** v1/coach/assistants/{assistant id}/athletes](Coach-Get-Assistant-Athletes)
  * [**GET** v1/coach/profile](Coach-Get-Profile)
* events:write
  * [**POST** v2/events](Event-Create)
* events:read
  * [**GET** v2/events/next](Event-Get-Next)
  * [**GET** v2/events/{date}](Event-Get-By-Date)
* file:write
  * [**POST** v3/file](File-Upload)
* metrics:read
  * [**GET** v2/metrics/{metric id}](v2-Metrics-Get)
  * [**GET** v2/metrics/{start date}/{end date}](v2-Metrics-Get-By-Date-Range)
  * [**GET** v2/metrics/{athlete id}/{start date}/{end date}](v2-Metrics-Get-Athlete-Metrics)
* metrics:write
  * [**POST** v1/metrics](Metrics-Create)  
  * [**POST** v2/metrics](v2-Metrics-Create)  
* notes:read
  * [**GET** v1/athletes/{athleteId:int}/notes](Athlete-Get-Calendar-Notes)
  * [**GET** v1/athletes/{athleteId:int}/notes/{noteId:int}](Athlete-Get-Calendar-Note-By-Id)
* notes:write
  * [**POST** v1/athletes/{athleteId:int}/notes](Athlete-Create-Calendar-Note)
  * [**PUT** v1/athletes/{athleteId:int}/notes/{noteId:int}](Athlete-Update-Calendar-Note)
  * [**DELETE** v1/athletes/{athleteId:int}/notes/{noteId:int}](Athlete-Delete-Calendar-Note)
* nutrition:read
  * [**GET** {v1/athletes/{athlete id}/nutrition](Athlete-Get-Nutrition)
* nutrition:write
  * [**POST** {v1/athletes/{athlete id}/nutrition](Athlete-Post-Nutrition)
  * [**PUT** {v1/athletes/{athlete id}/nutrition/{nutrition id}](Athlete-Put-Nutrition) 
  * [**DELETE** {v1/athletes/{athlete id}/nutrition/{nutrition id}](Athlete-Delete-Nutrition) 
* webhook:read-subscriptions
  * [**GET** v1/webhook/subscriptions](Webhook-Get-Subscriptions)
* webhook:write-subscriptions
  * [**POST** v1/webhook/subscriptions](Webhook-Create-Subscription)
  * [**PUT** v1/webhook/subscriptions/{subscription-id}](Webhook-Update-Subscription)
  * [**DELETE** v1/webhook/subscriptions/{subscription-id}](Webhook-Delete-Subscription)
* workouts:plan
  * [**GET** v2/workouts/plan](Planned-Workouts-Get)
  * [**POST** v2/workouts/plan](Workouts-Create)
  * [**PUT** v2/workouts/plan/{id}](Workouts-Update)
  * [**DELETE** v2/workouts/id/{id}](Workouts-Delete)
  * [**DELETE** v2/workouts/{athlete id}/id/{id}](Workouts-Delete-Athlete-Workouts-By-Id)
* workouts:read
  * [**GET** v2/workouts/{athlete id}/{start date}/{end date}](Workouts-Get-Athlete-Workouts)
  * [**GET** v2/workouts/{start date}/{end date}](Workouts-Get)
  * [**GET** v2/workouts/changed?date={date}](Workouts-Get-Changed)
  * [**GET** v2/workouts/{athlete id}/changed?date={date}](Workouts-Get-Changed-For-Athlete)
  * [**GET** v2/workouts/id/{id}](Workouts-Get-By-Id)
  * [**GET** v2/workouts/{athlete id}/id/{id}](Workouts-Get-Athlete-Workouts-By-Id)
  * [**GET** v2/workouts/id/{id}/meanmaxes](Workouts-Get-Mean-Max-Data)
  * [**GET** v2/workouts/{athlete id}/id/{id}/meanmaxes](Workouts-Get-Athlete-Mean-Max-Data)
  * [**GET** v2/workouts/id/{id}/timeinzones](Workouts-Get-Time-in-Zones)
  * [**GET** v2/workouts/{athlete id}/id/{id}/timeinzones](Workouts-Get-Athlete-Time-in-Zones)
  * [**GET** v2/athletes/{athleteId}/strength-workouts](Strength-Workouts-Get)
* workouts:wod
  * [**GET** v2/workouts/wod/{date}](Workout-Of-The-Day-Get)
  * [**GET** v2/workouts/wod/file/{workout id}/?format={file format}](Workout-Of-The-Day-Structured-Workout-File)
* workouts:details
  * [**GET** v2/workouts/id/{id}/details](Workouts-Get-Details)
  * [**GET** v2/workouts/{athlete id}/id/{id}/details](Workouts-Get-Athlete-Details)
  * [**POST** v2/workouts/{athleteId}/id/{workoutId}/comment](Post-Workout-Comment-Create)
* routes:read
  * [**GET** v2/athletes/{athlete-id}/routes](Routes-Get)
* routes:write
  * [**POST** v2/athlete/{athlete-id}/routes](Routes-Post)
<!-- * zones:read
  * [**GET** v1/coach/{coach id}/zones/calculators](Coach-Get-Calculators)
  * [**GET** v1/athletes/{athlete id}/zones/heartrate](Athlete-Get-Heart-Rate-Zones)
  * [**GET** v1/athletes/{athlete id}/zones/power](Athlete-Get-Power-Zones)
  * [**GET** v1/athletes/{athlete id}/zones/speed](Athlete-Get-Speed-Zones)
* zones:write
  * [**PUT** v1/athletes/{athlete id}/zones/heartrate](Athlete-Put-Heart-Rate-Zones)
  * [**PUT** v1/athletes/{athlete id}/zones/power](Athlete-Put-Power-Zones)
  * [**PUT** v1/athletes/{athlete id}/zones/speed](Athlete-Put-Speed-Zones) -->

## Objects
* [**Events**](Event-Object)
* [**Metrics**](Metrics-Object)
* [**Workouts**](Workouts-Object)
* [**Strength Workouts**](Strength-Workouts-Object)
<!-- * [**Heart Rate Zones**](Heart-Rate-Zones-Object)
* [**Power Zones**](Power-Zones-Object)
* [**Speed Zones**](Speed-Zones-Object) -->
