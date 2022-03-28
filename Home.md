## TrainingPeaks Public API

## Upcoming API Changes

>## Workout ID changes from Int32 to Int64
>### 2022-04-01 to 2022-11-15
>
>- WorkoutId, and a few related identifiers, will change from from 32 bit integers to 64 bit integers
>- Existing workout IDs will remain as 32 bit integers, and new workout IDs will begin to exceed 32 bits sometime after 2022-11-15
>- New workout endpoint versions will be available by 2022-04-01
>- Old endpoints will be deprecated on or after 2022-11-15
>
>View the [Workout ID Changes](Workout-ID-Changes) page for more details.

>## File upload changes from synchronous to asynchronous
>### 2022-04-01 to 2023-04-01
>
>- Asynchronous file uploads (POST a file, receive a tracking id, then poll for updates) will be available by 2022-04-01
>- Synchronous file uploads (POST a file, immediately receive a workout in the response) will be deprecated after 2023-04-01
>- We strongly encourage you to adopt the new endpoint before 2022-11-15 if possible, while you're making other updates for the workout id changes
>
>View the [File Upload](File-Upload) page for more details

## API Overview

The TrainingPeaks public API was designed to allow authenticated external third parties access to data in TrainingPeaks. To use the API you will need the application credentials given to you by TrainingPeaks. All requests to the API require a valid OAuth token, which identifies the application and the user account that the application is accessing data on behalf of.

* [OAuth Documentation](OAuth)
* [API Documentation](API-Endpoints)
* [TrainingPeaks Media Kit](Image-Assets)

## API Requests
A [valid access token](OAuth) is requires for every API request. Requests must be made over an HTTPS connection and include an `Authorization` header of type `Bearer` with your access token value.

```
POST /v3/file HTTP/1.1
Host: api.sandbox.trainingpeaks.com
Content-Type: application/json
Authorization: Bearer gAAAAMYien...
Accept: application/json
User-Agent: [Name of your application or client_identifier]/[version number]
```

*Note the space between Bearer and the token.*

API requests are made using JSON data passing a `Content-Type` of `application/json` and `Accept` header of `application/json`. By default all API requests will return JSON data.

## Test and Production Systems
TrainingPeaks provides a test system, called sandbox, for testing before going to production. The sandbox system is a stable environment that differs from the production system in very minor ways, mostly hardware resources. The sandbox system database is refreshed from production each weekend and code is updated continuously being released to production.

To access either the test or production systems, you will need a valid TrainingPeaks account. The API can be found at the following URLs:
System URL
* **Sandbox**
  - https://api.sandbox.trainingpeaks.com
* **Production**
  - https://api.trainingpeaks.com

## API Responses
The API will respond to requests using HTTP status codes. Please refer to [API Response Codes](https://github.com/TrainingPeaks/PartnersAPI/wiki/API-Response-Codes)