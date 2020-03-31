#### Endpoint:
  - **/v1/coach/assistants/{assistant_coach_id}**
  - HTTP Method: **GET**
  - Required Scope: **coach:athlete**
  - Input: 
    - Assistant Coach's Id. Required. 

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/coach/assistants/{assistant_coach_id}

Production:
https://api.trainingpeaks.com/v1/coach/assistants/{assistant_coach_id}
```

Returns: A coach's profile
```json
[{
    "Id": 234567,
    "FirstName": "Steve",
    "LastName": "McQueen"
}]
```
