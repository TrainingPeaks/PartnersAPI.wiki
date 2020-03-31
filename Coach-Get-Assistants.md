#### Endpoint:
  - **/v1/coach/assistants**
  - HTTP Method: **GET**
  - Required Scope: **coach:athlete**

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/coach/assistants

Production:
https://api.trainingpeaks.com/v1/coach/assistants
```

Returns: A list of coach profiles
```json
[{
    "Id": 123456,
    "FirstName": "John",
    "LastName": "Doe"
},
{
    "Id": 234567,
    "FirstName": "Steve",
    "LastName": "McQueen"
}]
```
