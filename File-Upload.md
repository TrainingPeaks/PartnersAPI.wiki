Upload a new device file to a user account.

* Resource endpoint: **/v1/file**
* HTTP Method: **POST**
* OAuth Scope Required: **file:write**

Data structure with the following fields:
* UploadClient: string, required. 
  - String identifying the client uploading the file. This is the name of your application or service.
* Filename: string, required.
  - Original name of the file with file extension that identifies the type of file, such as "2014-05-19-15-07-22.fit"
  - The filename must not contain any of the following reserved characters: / \ ? % * : | " < > . or [space]
* Data: string, required.
  - **Base64** encoded file contents. GZipped files are supported to decrease size, especially for large XML format files.
* WorkoutDay: DateTime, optional. 
  - Optional day of workout which overrides the date contained in the file.
  - Format: yyyy-MM-dd or yyyy-MM-ddT00:00:00 (ISO 8601) 
* StartTime: DateTime, optional. 
  - Optional start time of the workout which overrides the start time contained in the file.
  - Format: yyyy-MM-dd HH:mm:ss or yyyy-MM-ddTHH:mm:ss (ISO 8601) 
* SetWorkoutPublic: boolean, optional.
* Title: string, optional. 
  - Optional title that will be used for the workout.
* Comment: string, optional.
  - Optional comment that will be added to the workout.
* Type: string, optional, case insensitive. 
  - Optional sport type that the workout will be set to. When not provided, the type will be read from the file data. Supported types are: swim, bike, run, x-train, mtb, strength, xc-ski, rowing, walk, other.  

Please refer to additional information on [WorkoutDay and StartTime override](https://github.com/TrainingPeaks/PartnersAPI/wiki/WorkoutDay-and-StartTime-overrides)

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/file

Production:
https://api.trainingpeaks.com/v1/file
```

Example:
```json
{
    "UploadClient": "test application",
    "Filename": "2014-04-15-12-57-59.fit",
    "Data": "DhArAxU...",
    "Title": "Test Title",
    "Comment": "Test upload public API",
    "Type": "Swim",
    "WorkoutDay": "2020-01-31T00:00:00",
    "StartTime": "2020-01-31T17:59:59"
}
```
Returns:
An array of workouts, see [Workouts-Object](Workouts-Object) for a complete list of workout properties

Example:
```json
[
  {
    "AthleteId": 570649,
    "CadenceAverage": 81,
    "CadenceMaximum": 122,
    "Calories": 742,
    "Completed": false,
    "Distance": 39647.4609375,
    "ElevationAverage": 1603.8306884765625,
    "ElevationGain": 313.0,
    "ElevationLoss": 306.0,
    "ElevationMaximum": 1735.0,
    "ElevationMinimum": 1548.60009765625,
    "Energy": 742.105,
    "HeartRateAverage": 153,
    "HeartRateMaximum": 178,
    "HeartRateMinimum": 90,
    "IF": 0.9356240333684082,
    "Id": 1234567890,
    "NormalizedPower": 187.0,
    "PowerAverage": 167,
    "PowerMaximum": 524,
    "StartTime": "2014-04-15T12:57:59",
    "TempAvg": 15.8412943,
    "TempMax": 20.0,
    "TempMin": 14.0,
    "TotalTime": 1.2443747520446777,
    "TssActual": 108.16,
    "TssCalculationMethod": "Power",
    "VelocityAverage": 8.850000381469727,
    "VelocityMaximum": 19.80699920654297,
    "WorkoutDay": "2014-04-15T00:00:00",
    "WorkoutType": "Bike"
  }
]
```
Potential Status Codes:  
| Status Code | Description
| --- | ---
| 200 | OK - Success
| 400 | Bad request or No workouts in  the file
| 415 | Unsupported Media Type
| 422 | Not processable - Duplicate of the file already uploaded
| 500 | Internal Server Error
| 501 | Not Implemented - File contains too many workouts

