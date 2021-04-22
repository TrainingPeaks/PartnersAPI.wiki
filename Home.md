## TrainingPeaks Public API

## Overview

The TrainingPeaks public API was designed to allow authenticated external third parties access to data in TrainingPeaks. To use the API you will need the application credentials given to you by TrainingPeaks. All requests to the API require a valid OAuth token, which identifies the application and the user account that the application is accessing data on behalf of.

* [OAuth Documentation](OAuth)
* [API Documentation](API-Endpoints)
* [TrainingPeaks Media Kit](Image-Assets)

## API Requests
A [valid access token](OAuth) is requires for every API request. Requests must be made over an HTTPS connection and include an `Authorization` header of type `Bearer` with your access token value.

```
POST /v1/file HTTP/1.1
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
The API will respond to requests using HTTP status codes. Below are some common status codes your application may receive:

* **2XX** - Status codes in the 200 range denote success.
  * A status of 200 (OK) is typical, but the documentation for each endpoint may specify other successful status codes in this range.
* **302** - Object moved.
  * Typically returned by the API if your request is made over an insecure HTTP connection.
* **4XX** - Status codes in the 400 range denote client errors. Common responses include:
* **400** - Bad request - bad or missing data was passed to the endpoint.
* **401** - Unauthorized - bad, expired or missing authorization header.
* **405** - Method not allowed
* **500** - Server Error.
  * If a status code 500 is returned there was an error on the server processing your request. Server errors are recorded and the servers are monitored for errors.
* **503** - Service Unavailable.
  * If you receive a status code of 503 our system is temporarily unavailable, most likely for system maintenance. You should retry your request later.

For more information see the [HTTP RFC for HTTP status codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html).