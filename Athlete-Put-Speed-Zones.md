#### Endpoint:
  - **/v1/athletes/{athlete id}/zones/speed**
  - HTTP Method: **PUT**
  - Required Scope: **zones:write**
  - Input:
    * [Speed Zones Object](Speed-Zones-Object)
        * The endpoint expects a speed zones object.
        * Workout type id: Required.
        * Athlete id:  Required.
        * To update speed zones:
        * The speed zones can be updated 3 ways:
            * Zones array
            * Calculator id
            * Threshold and distance is required
            * Custom calculator id
            * Threshold and distance is required
            * Id can be retrieved via the [/v1/coach/{coach id}/zones/calculators](Coach-Get-Calculators) endpoint
        * To update the threshold value only:
            * Threshold value isequired.
    * Accepts multiple speed zones objects per request

```
Valid workout type ids for speed zones:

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
Valid calculator ids for speed zones:

Undefined = 0,
FrielRunningFromTestDistance = 1,          // Joe Friel Running from Test Distance
FrielRunningFromThresholdSpeed = 2,        // Joe Friel Running from Threshold Speed
FrielSwimmingFromTestDistance = 3,         // Joe Friel Swimming from Test Distance
PZIFromTestDistance = 4,                   // PZI from Test Distance
PZIFromThresholdSpeed = 5,                 // PZI from Threshold Speed
CTSFromSecondsPer100mV1 = 6,               // CTS from Seconds per 100m V1
CTSFromDistancePer8MinutesV1 = 7,          // CTS from Distance per 8 Minutes V1
CtsRunningFromThresholdSpeed = 8,          // CTS Running from Threshold Speed
UsatPaceForRunning = 9,                    // USAT Pace for Running
MattFitzgeraldRunDistance = 10,            // Matt Fitzgerald Run Distance
MattFitzgeraldRunThreshold = 11,           // Matt Fitzgerald Run Threshold
MattFitzgeraldSwimFromThresholdSpeed = 12, // Matt Fitzgerald Swim from Threshold Speed
MyProCoachSwimmingFromThresholdSpeed = 13, // MyProCoach Swimming from Threshold Speed
MyProCoachRunningFromThresholdSpeed = 14   // MyProCoach Running from Threshold Speed
```

```
Valid speed zones distances:

Undefined = 0,
ThreeKm = 1,
FiveKm = 2,
TenKm = 3,
OneHundredMeters = 4,
OneThousandMeters = 5,
OneThousandYards = 6,
OneMile = 7,
HalfMarathon = 8,
Marathon = 9
```

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/zones/speed

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/zones/speed
```

Example of how to format your data:
```json
[
    //update via calculator id
    {
        "Threshold": 170.0,
        "WorkoutTypeId": 0,
        "CalculatorId": 10,
        "Distance": 2
    },
    //update via custom calculator id
    {
        "Threshold": 170,
        "WorkoutTypeId": 1,
        "CustomCalculatorId": 100,
        "Distance": 2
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
        "Threshold": 170.0,
        "WorkoutTypeId": 2,
    },
    //update threshold value only
    {
        "Threshold": 170.0,
        "WorkoutTypeId": 1,
    },
]