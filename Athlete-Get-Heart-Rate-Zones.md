#### Endpoint:
  - **/v1/athletes/{athlete id}/zones/heartrate**
  - HTTP Method: **GET**
  - Required Scope: **zones:read**
  - Input: 
    - Athlete Id (Required)


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/zones/heartrate

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/zones/heartrate
```

Returns:
All heart rate zones for an athlete
```json
[
    {
        "Zones": [
            {
                "Label": "Zone 1",
                "Maximum": 165,
                "Minimum": 153
            },
            {
                "Label": "Zone 2",
                "Maximum": 181,
                "Minimum": 166
            },
            {
                "Label": "Zone 3",
                "Maximum": 197,
                "Minimum": 182
            },
            {
                "Label": "Zone 4",
                "Maximum": 210,
                "Minimum": 198
            },
            {
                "Label": "Zone 5",
                "Maximum": 225,
                "Minimum": 211
            }
        ],
        "Threshold": 170,
        "MaximumHeartRate": 225,
        "RestingHeartRate": 60,
        "WorkoutTypeId": 0,
        "CalculatorId": 0,
        "CustomCalculatorId": null
    },
    {
        "Zones": [
            {
                "Label": "Zone 1: Recovery",
                "Maximum": 138,
                "Minimum": 0
            },
            {
                "Label": "Zone 2: Aerobic",
                "Maximum": 150,
                "Minimum": 139
            },
            {
                "Label": "Zone 3: Tempo",
                "Maximum": 158,
                "Minimum": 151
            },
            {
                "Label": "Zone 4: SubThreshold",
                "Maximum": 169,
                "Minimum": 159
            },
            {
                "Label": "Zone 5A: SuperThreshold",
                "Maximum": 174,
                "Minimum": 170
            },
            {
                "Label": "Zone 5B: Aerobic Capacity",
                "Maximum": 179,
                "Minimum": 175
            },
            {
                "Label": "Zone 5C: Anaerobic Capacity",
                "Maximum": 255,
                "Minimum": 180
            }
        ],
        "Threshold": 170,
        "MaximumHeartRate": 225,
        "RestingHeartRate": 60,
        "WorkoutTypeId": 1,
        "CalculatorId": 1,
        "CustomCalculatorId": null
    }
]