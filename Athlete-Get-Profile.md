#### Endpoint:
  - **/v1/athlete/profile**
  - HTTP Method: **GET**
  - Required Scope: **athlete:profile**

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athlete/profile

Production:
https://api.trainingpeaks.com/v1/athlete/profile
```

Returns: An athlete’s profile
```json
{
    "Id": 123456,
    "FirstName": "John",
    "LastName": "Doe",
    "Email": "jdoe@gmail.com",
    "DateOfBirth": "1986-02-01T00:00:00",
    "CoachedBy": 987654,
    "Weight": 87.5223617553711
}
```
_Note: Weight is in kilograms_