## File Upload V4
This endpoint allows you to upload a file containing workout data in JSON format. The workout will be processed
asynchronously, and the response will include a file status URL in the `Location` header which can be used to check
the status of the upload.

* Resource endpoints:**/v4/file**
* HTTP Method: **POST**
* OAuth Scope Required: **file:write**
* Body: [File Upload Request](Requests/V4-File-Upload-Request)
* Returns: HTTP Accepted (202), with file status URL in `Location` header

## Check Upload Status V4
* Resource endpoints:**/v4/status/{fileTrackingId}** (returned in File Upload V4 endpoint `Location` Header)
* HTTP Method: **GET**
* OAuth Scope Required: **file:write**
* Returns:
    * if fileTrackingId is valid, http status code = 200, and FileStatus object is returned

## FileStatus Object

| Property           | Type   | Notes                                |
|--------------------|--------|--------------------------------------|
| Completed          | bool   | true if processing has finished      |
| Status             | string | Success or error details             |
| WorkoutIds         | long[] | list of Workout IDs created          |
| StrengthWorkoutIds | long[] | list of Strength Workout IDs created |

### Example
```json
{
    "Completed": true,
    "Status": "Success",
    "WorkoutIds": [],
    "StrengthWorkoutIds": [
        1234
    ]
}
```