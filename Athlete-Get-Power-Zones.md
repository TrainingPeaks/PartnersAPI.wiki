#### Endpoint:
  - **/v1/athletes/{athlete id}/zones/power**
  - HTTP Method: **GET**
  - Required Scope: **zones:read**
  - Input: 
    - Athlete Id (Required)


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/zones/power

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/zones/power
```

Returns:
All power zones for an athlete
```json
[
    {
        "Zones": [
            {
                "Label": "Zone 1: Easy",
                "Maximum": 136,
                "Minimum": 110
            },
            {
                "Label": "Zone 2: Moderate",
                "Maximum": 153,
                "Minimum": 137
            },
            {
                "Label": "Zone 3: Threshold",
                "Maximum": 170,
                "Minimum": 154
            },
            {
                "Label": "Zone 4: Interval",
                "Maximum": 196,
                "Minimum": 171
            },
            {
                "Label": "Zone 5: Repetition",
                "Maximum": 2000,
                "Minimum": 197
            }
        ],
        "Threshold": 170,
        "WorkoutTypeId": 0,
        "CalculatorId": 11,
        "CustomCalculatorId": null
    },
    {
        "Zones": [
            {
                "Label": "Zone 1 - Recovery/Walking",
                "Maximum": 112,
                "Minimum": 0
            },
            {
                "Label": "Zone 2 - Endurance",
                "Maximum": 123,
                "Minimum": 113
            },
            {
                "Label": "Zone 3 - Tempo",
                "Maximum": 133,
                "Minimum": 124
            },
            {
                "Label": "Zone 4 - Threshold",
                "Maximum": 147,
                "Minimum": 134
            },
            {
                "Label": "Zone 5 - High Intensity",
                "Maximum": 161,
                "Minimum": 148
            },
            {
                "Label": "Zone 6 - VO2",
                "Maximum": 179,
                "Minimum": 162
            },
            {
                "Label": "Zone 7 - Anaerobic Capacity/Peak Power",
                "Maximum": 2000,
                "Minimum": 180
            }
        ],
        "Threshold": 135,
        "WorkoutTypeId": 8,
        "CalculatorId": 4,
        "CustomCalculatorId": null
    }
]