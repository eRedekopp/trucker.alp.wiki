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

* **Experiment Parameters**
  * Miscellaneous experiment parameters
  * `averageMPG`: The average fuel economy of truckers, in MPG. This gets randomized around a normal distribution for each trip taken by a trucker.
    * **TODO** This should just be constant. Needless complexity.
  * `fuelCapacityGals`: Total fuel capacity of each trucker, constant for all truckers.
  * `numOfDrivers`: Total number of drivers in the simulation.
  * `allowUnsafeStops`: Will truckers stop overnight in unsafe locations (e.g. on the side of the highway) if no better options exist? If no, they will break their hours for a long as it takes to find a suitable truck stop, gas station, or rest area.
  * `probShipperIsInSameCityAsReceiver`: When a trucker delivers a load, what is the probability that the next one they pick up will be in the same city?
  * `maxMilesToShipper`: When a trucker delivers a load and the next load they pick up is not in the same city, how far away can the other city be? 
    * Note that this is specifically only for when truckers have dropped off a load and are on their way to pick up another one. These trips are much shorter than deliveries whose lengths are not affected  by this parameters.
  * `experimentRegionName`: The name of the geographical region in which the experiment will occur. The largest usable area is "contiguous united states", but can be reduced to an individual state by setting this parameter to the state name, e.g. "texas".
  * `gravityModelTau`: The parameter `tau` for the gravity model probability distribution used to select trucker destinations. **TODO** add more detail.
  * `disable78DayRule`: If yes, the experiment disables the maximum 7-day and 8-day duty hour rules for truckers, and truckers will not consider them in their calculations. This is effectively the same as setting `maxDutyHours7Day` and `maxDutyHours8Day` to infinity.

* **Driver Behaviour**
  * `doTrucksReturnHome`: If no, then truckers are in a single long driving period and never return home for home rest.
  * `targetDaysInDrivingPeriod`: If home rests are enabled, trucks will drive for this many days before returning home from wherever they are.