#### Endpoint:
  - **/v1/athletes/{athlete id}/zones/speed**
  - HTTP Method: **GET**
  - Required Scope: **zones:read**
  - Input: 
    - Athlete Id (Required)


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/zones/speed

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/zones/speed
```

Returns:
All speed zones for an athlete
```json
[
    {
        "Zones": [
            {
                "Label": "Zone 1",
                "Maximum": 88.445969476182711,
                "Minimum": 0.0
            },
            {
                "Label": "Zone 2",
                "Maximum": 100.08660029756417,
                "Minimum": 88.445969476182711
            },
            {
                "Label": "Zone 3",
                "Maximum": 107.73289701356964,
                "Minimum": 100.08660029756417
            },
            {
                "Label": "Zone 4",
                "Maximum": 114.12383158217123,
                "Minimum": 107.73289701356964
            },
            {
                "Label": "Zone 5a",
                "Maximum": 117.88991802438288,
                "Minimum": 114.12383158217123
            },
            {
                "Label": "Zone 5b",
                "Maximum": 127.13394838253876,
                "Minimum": 117.88991802438288
            },
            {
                "Label": "Zone 5c",
                "Maximum": 1609.34,
                "Minimum": 127.13394838253876
            }
        ],
        "Threshold": 114.12383158217123,
        "Distance": 2,
        "WorkoutTypeId": 0,
        "CalculatorId": 1,
        "CustomCalculatorId": null
    }
]