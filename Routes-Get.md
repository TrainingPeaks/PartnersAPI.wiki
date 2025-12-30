Routes

Returns a list of uploaded route metadata for the given athlete.

* Resource endpoint /v2/athletes/{athlete-id}/routes
* HTTP Method: GET
* OAuth Scope Required: routes:read


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v2/athletes/12345/routes

Production:
https://api.trainingpeaks.com/v2/athletes/12345/routes
```

Returns:

An array of route metadata objects, see the [Routes](Routes-Object) for a complete list of properties.

Example:

```json
[
  {
    "Id": 2,
    "FileHash": "eb3fa47b-da04-e380-50bf-56648698b334",
    "IsDefault": true,
    "WarningMessage": null,
    "OwnerPersonId": 1234567,
    "Name": "Mountain Trail",
    "FileName": "mtntrail.gpx",
    "Description": "An awesome mountain trail.",
    "ApplyCorrections": true
  },
  {
    "Id": 3,
    "FileHash": "4d610e1e-007d-c277-702e-8c054428ada3",
    "IsDefault": true,
    "WarningMessage": null,
    "OwnerPersonId": 1234567,
    "Name": "Gravel Road",
    "FileName": "gravelroad.gpx",
    "Description": "A gravel road.",
    "ApplyCorrections": true
  }
]
```