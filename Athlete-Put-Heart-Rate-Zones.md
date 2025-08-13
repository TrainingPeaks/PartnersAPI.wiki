#### Endpoint:
  - **/v1/athletes/{athlete id}/zones/heartrate**
  - HTTP Method: **PUT**
  - Required Scope: **zones:write**
  - Input:
    * [Heart Rate Zones Object](Heart-Rate-Zones-Object)
        * The endpoint expects a heart rate zones object.
        * Workout type id: Required.
        * To update heart rate zones:
        * The heart rate zones can be updated 3 ways:
            * Zones array
            * Calculator id
            * Threshold, maximum heart rate and resting heart rate required
            * Custom calculator id
            * Threshold, maximum heart rate and resting heart rate required
            * Id can be retrieved via the [/v1/coach/{coach id}/zones/calculators](Coach-Get-Calculators) endpoint
        * To update threshold, maximum heart rate and resting heart rate values only:
            * Threshold: Required.
            * Maximum heart rate: Required.
            * Resting heart rate: Required.
    * Accepts multiple heart rate zones objects per request

```
Valid workout type ids for heart rate zones:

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
Valid calculator ids for heart rate zones:

Undefined = 0,
FrielZone = 1,                    // Joe Friel
FrielRunZone = 2,                 // Joe Friel Running
FrielBikeZone = 3,                // Joe Friel Cycling
CogganZone = 4,                   // Andy Coggan
CycleSmartZone = 5,               // CycleSmart
USACZone = 6,                     // USAC
BCFZone = 7,                      // BCF
EdwardsZone = 8,                  // Edwards
TimexZone = 9,                    // Timex
KeenZone = 10,                    // Keen
SternZone = 11,                   // Stern
KarvonenZone = 12,                // Karvonen
ACSMZone = 13,                    // ACSM
TimexManualZone = 14,             // Timex Manual
CTSZoneV1 = 17,                   // Carmichael Training Systems V1
CTSRunZoneV1 = 18,                // CTS Running V1
DurataZone = 19,                  // Durata
Linear3 = 20,                     // Linear 3 zones
Linear5 = 21,                     // Linear 5 zones
Linear7 = 22,                     // Linear 7 zones
CTSZone = 23,                     // Carmichael Training Systems
CTSRunZone = 24,                  // CTS Running
UsatZone = 25,                    // USAT
UsatHrZoneForCycling = 26,        // USAT HR for Cycling
UsatHrZoneForRunning = 27,        // USAT HR for Running
UsatPowerForCyclingZone = 28,     // USAT Power for Cycling
UsatPaceForRunning = 29,          // USAT Pace for Running
MattFitzgeraldHrForRunCycle = 30, // Matt Fitzgerald HR
MyProCoachRunHr = 31,             // MyProCoach Running HR
MyProCoachCycleHr = 32,           // MyProCoach Cycling HR
MyProCoachHr = 33                 // MyProCoach HR
```

Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/zones/heartrate

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/zones/heartrate
```

Example of how to format your data:
```json
[
    //update via calculator id
    {
        "Threshold": 170,
        "MaximumHeartRate": 225,
        "RestingHeartRate": 60,
        "WorkoutTypeId": 0,
        "CalculatorId": 10,
    },
    //update via custom calculator id
    {
        "Threshold": 170,
        "MaximumHeartRate": 225,
        "RestingHeartRate": 60,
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
        "MaximumHeartRate": 225,
        "RestingHeartRate": 60,
        "WorkoutTypeId": 2,
    },
    //update threshold, max heart rate and resting heart rate values only
    {
        "Threshold": 170,
        "MaximumHeartRate": 225,
        "RestingHeartRate": 60,
        "WorkoutTypeId": 1,
    },
]