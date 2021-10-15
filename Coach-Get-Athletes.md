#### Endpoint:
- **/v1/coach/athletes**
- HTTP Method: **GET**
- Required Scope: **coach:athletes**

Example Endpoint:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/coach/athletes

Production:
https://api.trainingpeaks.com/v1/coach/athletes
```

Returns: An array of the coaches athletes
``` json
[
  {
    "Id": 123456,
    "FirstName": "John1",
    "LastName": "Doe1",
    "Email": "john.doe@gmail.com",
    "CoachedBy": 987654,
    "IsPremium": true
  },
  {
    "Id": 123457,
    "FirstName": "John2",
    "LastName": "Doe2",
    "Email": "john.doe2@yahoo.com",
    "CoachedBy": 987653,
    "IsPremium": false
  },
  {
    "Id": 1234568,
    "FirstName": "John3",
    "LastName": "Doe3",
    "Email": "doe3@yahoo.com",
    "CoachedBy": 987654,
    "IsPremium": true
  }
]
```
Note: IsPremium indicates if the athlete has access to Premium features. (Athletes with trial subscription to premium features are excluded.)