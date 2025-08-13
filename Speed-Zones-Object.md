## Speed Zones Object Properties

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
	"Distance": 2, 
	"WorkoutTypeId": 0,
	"CalculatorId": 0,
	"CustomCalculatorId": null
}
```

### Zones Object
| Property | Type | Units | Notes |
|----------|------|-------|--------------------|
| WorkoutTypeId | int | | Unique workout identifier |
| Threshold | double | m/s  | | 
| Distance | int |  |  Unique distance identifier |
| CalculatorId | int | | Unique calculator identifier | 
| CustomCalculatorId | int |  | Unique custom calculator identifier |
| Zones | List<Zone> |  | |

### Zone Object
| Property | Type | Units | Notes |
|----------|------|-------|--------------------|
| Label | string | | |
| Maximum | double |  | |
| Minimum | double |  | |