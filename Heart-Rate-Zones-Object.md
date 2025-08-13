## Heart Rate Zones Object Properties

Example:

```json
{
	"Zones": [
		{
			"Label": "Zone 1",
			"Maximum": 136.0,
			"Minimum": 127.5
		},
		{
			"Label": "Zone 2",
			"Maximum": 153.0,
			"Minimum": 136.0
		},
		{
			"Label": "Zone 3",
			"Maximum": 161.5,
			"Minimum": 153.0
		},
		{
			"Label": "Zone 4",
			"Maximum": 170.0,
			"Minimum": 161.5
		},
		{
			"Label": "Zone 5",
			"Maximum": 1698.3,
			"Minimum": 170.0
		}
	],
	"Threshold": 170,
	"MaximumHeartRate": 220, 
	"RestingHeartRate": 60,  
	"WorkoutTypeId": 0,
	"CalculatorId": 14,
	"CustomCalculatorId": null
}
```

### Heart Rate Zones Object
| Property | Type | Units | Notes |
|----------|------|-------|--------------------|
| WorkoutTypeId | int | | Unique workout identifier |
| Threshold | ushort | bpm | | 
| MaximumHeartRate | ushort | bpm | |
| RestingHeartRate | ushort | bpm | |
| CalculatorId | int | | Unique calculator identifier | 
| CustomCalculatorId | int |  | Unique custom calculator identifier |
| Zones | List<Zone> |  | |

### Zone Object
| Property | Type | Units | Notes |
|----------|------|-------|--------------------|
| Label | string | | |
| Maximum | double |  | |
| Minimum | double |  | |