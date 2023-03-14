## Metrics Object


| Property            | Type   | Units   | Notes                                                                                                                               |
|------------------------|--------|---------|-------------------------------------------------------------------------------------------------------------------------------------------|
| MetricId               | int    | | |
| AthleteId              | int    | | |
| DateTime               | datetime | | User-local datetime without timezone qualification. Will be truncated to the minute. |
| TimeZoneId             | string | | **[obsolete]** If TimeZoneId is supplied, metrics will be displayed as local time in this time zone. Otherwise, metrics will be displayed as local time in user’s default time zone. [IANA time zone id](https://www.iana.org/time-zones) / [IANA Wiki](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) |
| UploadClient           | string | | Typically this would be the name of your application or service |
| Appetite               | string |         | ExtremelyHungry, VeryHungry, Hungry, Satisfied, Full, VeryFull ExtremelyFull                                                                   |
| BloodGlucose           | int    | mg/dL   | Min: 0 Max: 600 |
| BMI                    | float  | kg/m2   | Min:0 Max:50                                                                                                                              |
| BMR                    | float  | kcal/day | Min: 500 Max: 20000 |
| Diastolic              | int    | mmHg    | Min:10 Max:140                                                                                                                            |
| Fatigue                | string |         | None, VeryLow, Low, Average, High, VeryHigh Extreme                                                                                            |
| HRV                    | float  |         | min:0 Max:200                                                                                                                             |
| HydrationLevel         | string |         | ExtremelyHydrated, VeryHydrated, Hydrated, Normal, Dehydrated, VeryDehydrated, ExtremelyDehydrated |
| Injury                 | string |         | ExtremelyInjured, VeryInjured, Injured, SlightlyInjured,  BelowAverage, AboveAverage, Well Healthy, VeryHealthy, ExtremelyHealthy                 |
| InsulinUnits           | float  |         | Min: 0 Max: 10000 |
| InsulinType            | string |         |                   |
| Menstruation           | string |         | None, VeryLight, Light, Medium, Heavy, VeryHeavy Extreme                                                                                       |
| Mood                   | string |         | WorseThanNormal, Normal, BetterThanNormal |
| Motivation             | string |         | ExtremelyUnmotivated, VeryUnmotivated, Unmotivated, Uninspired, BelowAverage, AboveAverage, Inspired, Motivated, VeryMotivated, ExtremelyMotivated |
| MuscleMass             | float  | kg      | Min:0 Max:1000                                                                                                                            |
| Notes                  | string |         |                                                                                                                                           |
| NumberTimesWoken       | int    | count   | Min:0 Max:1000                                                                                                                            |
| OverallFeeling         | string |         | Horrible, ExtremelyPoor, Poor, Bad, BelowAverage, AboveAverage, Good, Superior ExtremelySuperior Best                                            |
| PercentFat             | float  | percent | Min:0 Max:80                                                                                                                              |
| Pulse                  | int    | BPM     | Min:10 Max:200                                                                                                                            |
| RestwiseScore          | string |         | Score10, Score20, Score30, Score40, Score50, Score60, Score70, Score80, Score90 Score100                                                          |
| RMR | float | kcal/day | Min: 500 Max: 5000 |
| Sickness               | string |         | ExtremelySick, VerySick, Sick, SlightlySick, Healthy ExtremelyHealthy                                                                         |
| SkinFold | float | mm | Min: 0 Max: 300 |
| SleepElevationInMeters | float  | meters  | Min:-457 Max: 9144                                                                                                                        |
| SleepHours             | float  | hours   | Min: 0 Max:72                                                                                                                             |
| SleepQuality           | string |         | Horrible, Poor, Bad, Average, Good, Better Best                                                                                                |
| Soreness               | string |         | None, ExtremelyLow, VeryLow, Low, ModeratelyLow, Moderate, ModeratelyHigh, High, VeryHigh, Extreme                                                 |
| SPO2                   | float  | percent | Min: 0 Max: 100                                                                                                                          |
| Steps                  | int    | count   | Min: 0 Max: 1000000000                                                                                                                    |
| Stress                 | string |         | None, VeryLow, Low, Average, High, VeryHigh, Extreme                                                                                            |
| Systolic               | int    | mmHg    | Min: 50 Max: 230                                                                                                                          |
| TimeInDeepSleep        | float  | hours   | Min: 0 Max: 72                                                                                                                            |
| TimeInLightSleep       | float  | hours   | Min: 0 Max: 72                                                                                                                            |
| TimeInRemSleep         | float  | hours   | Min: 0 Max: 72                                                                                                                            |
| TotalTimeAwake         | float  | hours   | Min: 0 Max: 72                                                                                                                            |
| UrineColor             | string |         | Clear, LightYellow, MediumYellow, Yellow, LightOrange, MediumOrange Orange                                                                     |
| WaterConsumption | float | ml | Min: 0 Max: 29573 |
| WaterPercent           | float  | percent | Min: 0 Max: 1000                                                                                                                          |
| WeightInKilograms      | float  | kg      | Min: 0 Max: 1000                                                                                                                          |
| YesterdaysTraining     | string |         | WorseThanNormal, Normal, BetterThanNormal RestDay                                                                                           |
