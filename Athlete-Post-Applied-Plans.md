#### Endpoint:
  - **v1/athletes/{athlete id}/applied-plans**
  - HTTP Method: **POST**
  - Required Scope: **applied-plans:write**
  - Input: 
    - Athlete Id (Required)
  - The endpoint expects an Applied Plan Object
    - Athlete id:  Required
    - Plan id: Required
    - Start type: Required
    - Target date:
      - Dependent on StartType. See explanation of start types below.


Example:
```
Testing:
https://api.sandbox.trainingpeaks.com/v1/athletes/{athlete id}/applied-plans

Production:
https://api.trainingpeaks.com/v1/athletes/{athlete id}/applied-plans
```

Returns:

An object representing a training plan applied to an athlete's account.


Example:
```json
[
    {
        "AppliedPlanId": 1001,
        "PlanId": 111100,
        "AthleteId": 1,
        "TargetDate": "2025-08-28T00:00:00",
        "StartType": 1
    }
]
```

Valid StartType values 

```
StartDate = 1,            
Event = 2,                
EndDate = 3, 
Live = 4,
LiveStaticStartDate = 5
```

**1. StartDate (start_date)**
* Description: The training plan starts on the specified target date and runs forward for the plan's duration.
* Date Calculation:
  * Start Date = Target Date
  * End Date = Target Date + (Plan Duration - 1) days
* Restrictions:
  * Target date cannot be in the past
  * Plan must have a valid duration
  * Target date is required

**2. Event (event)**
* Description: The training plan is scheduled to end on a specific event date, with the start date calculated backwards from the event.
* Date Calculation:
  * If ForceDate = true and EventDate is set: Plan ends exactly on the declared event date
  * If not forced: Plan ends on the target date
  * Start Date = End Date - (Plan Duration - 1) days
* Restrictions:
  * Target date cannot be in the past
  * Plan must have a valid duration

**3. EndDate (end_date)**
* Description: The training plan ends on the specified target date, with the start date calculated backwards from the end date.
* Date Calculation:
  * End Date = Target Date
  * Start Date = Target Date - (Plan Duration - 1) days
* Restrictions:
  * Target date cannot be in the past
  * Plan must have a valid duration
  * Target date is required

**4. Live (live)**
* Description: Uses the plan's own start and end dates, falling back to the target date if plan dates aren't set.
* Date Calculation:
  * Start Date = Plan's StartDate OR Target Date (if plan start date is null)
  * End Date = Plan's EndDate OR Target Date (if plan end date is null)
* Restrictions:
  * Target date cannot be in the past
  * This type is considered "dynamic" and can be updated when the underlying plan changes

**5. LiveStaticStartDate (live_static_start_date)**
* Description: Uses the target date as the start date but keeps the plan's original end date, creating a "sliding window" effect.
* Date Calculation:
  * Start Date = Target Date
  * End Date = Plan's EndDate
* Restrictions:
  * Target date cannot be in the past
  * Target date is required
  * Plan must have an EndDate set
  * This type is considered "dynamic" 


