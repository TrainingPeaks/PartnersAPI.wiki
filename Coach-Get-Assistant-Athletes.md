#### Endpoint:
  - **/v1/coach/assistants/{assistant_coach_id}/athletes**
  - HTTP Method: **GET**
  - Required Scope: **coach:athlete**
  - Input: 
    - Assistant Coach's Id. Required. 

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/coach/assistants/{assistant_coach_id}/athletes

Production:
https://api.trainingpeaks.com/v1/coach/assistants/{assistant_coach_id}/athletes
```

Returns: A list of athlete's profiles
```json
[
  {
    "Id": 123456,
    "FirstName": "John1",
    "LastName": "Doe1",
    "Email": "john.doe@gmail.com",
    "CoachedBy": 987654
  },
  {
    "Id": 123457,
    "FirstName": "John2",
    "LastName": "Doe2",
    "Email": "john.doe2@yahoo.com",
    "CoachedBy": 987653
  },
  {
    "Id": 1234568,
    "FirstName": "John3",
    "LastName": "Doe3",
    "Email": "doe3@yahoo.com",
    "CoachedBy": 987654
  }
]
```
