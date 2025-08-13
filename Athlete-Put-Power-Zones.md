#### Endpoint:
  - **/v1/athletes/{athlete id}/zones/power**
  - HTTP Method: **PUT**
  - Required Scope: **zones:write**
  - Input:
    * [Power Zones Object](Power-Zones-Object)
        * The endpoint expects a power zones object.
        * Workout type id: Required.
        * Athlete id:  Required.
        * To update power zones:
        * The power zones can be updated 3 ways:
            * Zones array
            * Calculator id
            * Threshold value is required
            * Custom calculator id
            * Threshold value is required
            * Id can be retrieved via the [/v1/coach/{coach id}/zones/calculators](Coach-Get-Calculators) endpoint
        * To update the threshold value only:
            * Threshold: Required.
    * Accepts multiple power zones objects per request

```
Valid workout type ids for power zones:

Default (unspecified) = 0,
Swim = 1,
Bike = 2,
Run = 3,
Brick = 4,
CrossTrain = 5,
Race = 6,
DayOff = 7,
MountainBike = 8,
Strength = 9,
Custom = 10,
CrossCountrySki = 11,
Row = 12,
Walk = 13,
Other = 100
```

```
Valid calculator ids for power zones:

Undefined = 0,
CogganZone = 1,                           // Andy Coggan
CarmichaelTrainingSystemsZoneV1 = 2,      // CTS V1
DurataZone = 3,                           // Durata
JimVanceRunningPower = 4,                 // Jim Vance Running
CarmichaelTrainingSystemsZone = 5,        // CTS
UsatPowerForCyclingZone = 6,              // USAT Power for Cycling
MattFitzgeraldRunningPower = 7,           // Matt Fitzgerald Running
MattFitzgeraldCyclingPower = 8,           // Matt Fitzgerald Cycling
MyProCoachCyclingPower = 9,               // MyProCoach Cycling
MyProCoachRunningPower = 10,              // MyProCoach Running
StrydRunningPower = 11                    // Stryd Running
```

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/zones/power

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/zones/power
```

Example of how to format your data:
```json
[
    //update via calculator id
    {
        "Threshold": 170,
        "WorkoutTypeId": 0,
        "CalculatorId": 10,
    },
    //update via custom calculator id
    {
        "Threshold": 170,
        "WorkoutTypeId": 1,
        "CustomCalculatorId": 100
    },
    //update via zones array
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
        "WorkoutTypeId": 2,
    },
    //update threshold value only
    {
        "Threshold": 170,
        "WorkoutTypeId": 1,
    },
]