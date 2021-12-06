## Workout Object Properties

### For Basic and Premium Athletes
| Property | Type | Units | Notes |
|----------|------|-------|--------------------|
| AthleteId | int | | Unique athlete identifier |
| Completed | bool | | |
| Description | string | | Returned only when includeDescription is set to `true` |
| Distance | float | meters | |
| DistancePlanned | float | meters | | 
| Id | int | | Unique workout identifier
| LastModifiedDate | datetime | | Date/Time, Timestamp based on Mountain time |
| PreActivityComment | string | |
| StartTime | datetime | Date/Time, local time | |
| StartTimePlanned | datetime | Date/Time, local time | |
| Structure | json string | [Workout Structure Object](Workout-Structure-Object) | Used only for POST/PUT method. This will be empty for GET methods. To get structure, refer to [this section in FAQ](https://github.com/TrainingPeaks/PartnersAPI/wiki/Frequently-Asked-Questions#how-to-get-structured-workout-for-the-planned-workouts) |
| Title | string | | Max of 500 characters |
| TotalTime | float | decimal hours | |
| TotalTimePlanned | float | decimal hours | |
| WorkoutDay | datetime | Date, local time | |
| WorkoutFileFormats | string array | | an array of supported export formats for this workout |
| WorkoutType | string | | swim, bike, run, x-train, mtb, strength, xc-ski, rowing, walk, other | 
| Url | string | | (read-only) Direct URL to the workout. If opened in mobile device with TrainingPeaks app, workout should be opened in the app. | 

### Additional Properties For Premium Athletes
| Property | Type | Units | Notes |
|----------|------|-------|--------------------|
| CadenceAverage | int | RPM/SPM | |
| CadenceMaximum | int | RPM/SPM | |
| Calories | int | kcals | |
| CaloriesPlanned | int | kcals | |
| ElevationAverage | float | meters | |
| ElevationGain | float | meters | |
| ElevationGainPlanned | float | meters | |
| ElevationLoss | float | meters | |
| ElevationMaximum | float | meters | |
| ElevationMinimum | float | meters | |
| Energy | float | kilojoules | |
| EnergyPlanned | float | kilojoules | |
| Feeling | int | scale of 0 to 10 | 1:strong - 3 - 5:normal - 7 - 9:weak |
| HeartRateAverage | int | bpm | |
| HeartRateMaximum | int | bpm | |
| HeartRateMinimum | int | bpm | |
| IF | float | | |
| IFPlanned | float | | |
| NormalizedPower | float | watts | |
| NormalizedSpeed | float | m/s | |
| PowerAverage | int | watts | |
| PowerMaximum | int | watts | |
| Rpe | int | Rated perceived exertion scale scale of 1 to 10| |
| Tags | string array | an array of tags for this workout | |
| TempAvg | float | celsius | |
| TempMax | float | celsius | |
| TempMin | float | celsius | |
| TorqueAverage | float | Nm | |
| TorqueMaximum | float | Nm | |
| TssActual | float | | |
| TssCalculationMethod | String | | Undefined(or manual entry), Power, Running, Swimming, HeartRate, Trimps | 
| TssPlanned | float | | |
| VelocityAverage | float | m/s | |
| VelocityMaximum | float | m/s | |
| VelocityPlanned | float | m/s | |

### Additional Properties For Coaches
| Property | Type | Units | Notes |
|----------|------|-------|--------------------|
| Hidden | bool | | Only available to coaches |
| Locked | bool | | Only available to coaches |