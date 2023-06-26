### Recurring Planned Outages
* **Sandbox** : Every Saturday at 6:00 PM (MST). We refresh the sandbox database from the production database. This process takes a few hours.   

---

## Upcoming API Changes
- No upcoming API changes planned

## Upcoming Maintenance Downtime
- No upcoming downtime planned

---

## Completed API Changes

### Workout ID changes from Int32 to Int64
- Old v1 workout endpoints deprecated and removed 5/2023
- No more changes planned
- View the [Workout ID Changes](Workout-ID-Changes) page for more details.

#### File upload changes from synchronous to asynchronous
- Old synchronous file upload v2 endpoints deprecated and removed 6/2023
- View the [File Upload](File-Upload) page for more details

### Metrics endpoint (read / write)
- Old v1 metrics endpoints deprecated and removed 6/2023
- DateTime is always treated as as a user-local time
  - Partners should pass it without timezone qualification on input
  - It will not be converted to UTC on output
  - TimeZoneId is ignored
- We are no longer copying Metrics data from production to sandbox environment

---

### Unplanned Outages
* **Production** : September-15-2022 09:15 AM (MST) - September-15-2022 09:35 AM (MST) : Database - unexpected lock.
* **Production** : April-06-2022 12:10 PM (MDT) - April-06-2022 2:10 PM (MDT) : Bug introduced was removed successfully.
* **Sandbox** : March-05-2022 6:10 PM (MST) - March-07-2022 8:30 AM (MST) : Failed sandbox database refresh.

### Completed Planned Outages
* **Production** : August-30-2022 06:00 AM (MDT) - August-30-2022 06:30 AM (MDT) : Scheduled maintenance.  
* **Production** : July-14-2022 05:30 AM (MDT) - July-14-2022 06:30 AM (MDT) : Database maintenance.  
* **Production** : April-9-2022 7:00 PM to 11:00 PM (MDT) - System maintenance    
* **Sandbox** : March-28-2022 11:30 AM (MST) - Failover testing, expecting slight performance degradation.    
* **Sandbox** : March-23-2022 7:30 AM (MST) - less than 2 hour   
* **Sandbox** : March-02-2022 1:00 PM (MST) - less than 2 hour 
