# Overview

The `Main` agent is relatively simple and doesn't contain much business logic. It mostly just gets everything ready and starts the simulation. 

# Parameters

The `Main` agent contains most of the parameters for the model. For convenience, these are separated into categories which are grouped together in the canvas area.

* **Legal Limits**
  * These mirror the actual laws on commercial driver hours-of-service limits.
  * `maxDutyHours7Day`: How many hours may a trucker be on-duty in each 7-day period? Real law defines this as being 60 hours.
  * `maxDutyHours8Day`: How many hours may a trucker be on-duty in each 8-day period? Real law defines this as being 70 hours.
  * `dutyHoursPerDay`: How many hours may a trucker be on-duty in between long rests?
  * `maxDrivingHoursBeforeShortRest`: How long is a trucker allowed to drive continuously before they're required to take a short rest? Real law defines this as being 8 hours.
  * `drivingHoursPerDay`: How many total hours may a trucker drive between long rests?
  * `resetRestHours`: How many hours must a trucker rest in order to reset the clock on their 60/70 hour rules? Real law defines this as being 34 hours.
  * `sleeperRestHours`: How many hours must a trucker rest in order to reset the clock on their duty hours per day and driving hours per day? Real law defines this as being 10 hours.
  * `shortRestHours`: How many hours must a driver rest during a short rest? Real law defines this as being 0.5 hours.