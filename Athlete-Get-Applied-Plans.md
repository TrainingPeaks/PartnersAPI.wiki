#### Endpoint:
  - **v1/athletes/{athlete id}/applied-plans?date={date}&pageSize={page size}&page={page}**
  - HTTP Method: **GET**
  - Required Scope: **applied-plans:read**
  - Input: 
    - Athlete Id (Required)
  - Query String parameters:
    - date: in UTC time. Required.
      - *Note: The minimum date is 2000-01-01T00:00:00Z, any date before this will return an error*
    - pageSize: (int) number of results to return per request. Max 100.
    - page: (int) zero based index for paging. 


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/applied-plans?date=2025-08-01T00:00:00.00000Z&pageSize=50&page0

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/applied-plans?date=2025-08-01T00:00:00.00000Z&pageSize=50&page0
```

Returns:

An array of training plans applied to an athlete's account. Only training plans owned by the caller will be displayed.


Example:
```json
[
    {
        "AppliedPlanId": 1001,
        "PlanId": 111100,
        "AthleteId": 1,
        "TargetDate": "2025-08-28T00:00:00",
        "StartType": 1
    }
]
```

Valid StartType values 

```
StartDate = 1,            
Event = 2,                
EndDate = 3, 
Live = 4,
LiveStaticStartDate = 5
```

- TargetDate used as StartDate
- TargetDate will default to event date if indicated by the training plan, else used as 
- TargetDate used as EndDate
- StartDate and EndDate will be set as indicated by the dynamic training plan. If no dates are specified on the training plan, TargetDate will be used for either null. value.
- TargetDate used as StartDate