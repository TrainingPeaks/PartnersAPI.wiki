#### Endpoint:
  - **/v1/coach/{coach id}/zones/calculators**
  - HTTP Method: **GET**
  - Required Scope: **zones:read**
  - Input: 
    - Coach Id (Required)


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/coach/{coach id}/zones/calculators

Production:
https://api.trainingpeaks.com/v1/coach/{coach id}/zones/calculators
```

Returns:
All custom calculators created by a coach
```json
[
    {
        "ZoneCalculatorId": 101,
        "ZoneCalculatorTypeId": 1,
        "ZoneCalculatorInputTypeId": 1,
        "PersonId": 1234,
        "ZoneCalculatorTitle": "Heart Rate Tests"
    },
    {
        "ZoneCalculatorId": 102,
        "ZoneCalculatorTypeId": 2,
        "ZoneCalculatorInputTypeId": 2,
        "PersonId": 1234,
        "ZoneCalculatorTitle": "Power Test"
    },
    {
        "ZoneCalculatorId": 103,
        "ZoneCalculatorTypeId": 1,
        "ZoneCalculatorInputTypeId": 1,
        "PersonId": 1234,
        "ZoneCalculatorTitle": "Heart Rate Test"
    },
    {
        "ZoneCalculatorId": 104,
        "ZoneCalculatorTypeId": 3,
        "ZoneCalculatorInputTypeId": 3,
        "PersonId": 1234,
        "ZoneCalculatorTitle": "Speed Test"
    }
]