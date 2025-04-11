# Overview

Locations are agents representing any place where a trucker might park, or might retrieve/deliver a load. These come in a few different varieties.

# Location Types

## Location (abstract class)

This is meant to be an abstract class and shouldn't be used directly. It has a lat, lon, name, and ID number. It also includes some logic for the built-in AnyLogic visualizations as well -- namely `setIsDestination` where a truck can tell the destination when it starts and stops driving toward a location, and `getVisualScale` which tells AnyLogic whether to draw the icon as extra big (if it is being targeted by at least one truck and this behaviour is enabled in the UI) or as normal size.

## StoppableLocation (abstract class)

This is meant to be an abstract class and shouldn't be used directly. It inherits from `Location` but adds a couple of extra details: a new parameter called `capacity` representing the maximum number of truckers who can be parked there at any time, and a network containing all the currently-parked trucks. Trucks connect to this network when they arrive at a StoppableLocation and disconnect when they leave. 

Before a truck can stop at a `StoppableLocation`, they must first ask whether there is space for them.  If the stop has space, it will reply with an acceptance message and the `Trucker` will park and be added to the network. If not, it replies with a rejection message and the truck is sent away without ever being added to the network. Before leaving, `Truckers` must send a message to the stop notifying it of their departure so it can be accounted for and removed from the network. This behaviour is also discussed in the *Stops* section of the `Trucker` agent documentation.

## City

A `City` is a `Location` where trucks can deliver or retrieve a load and nothing else. To deliver or retrieve a load, a trucker drives to the `City`'s (lat, lon) coordinates and stops; i.e. there is assumed to be only one shipper/receiver per city located at city centre. There is no representation of driving to a specific warehouse, nor is there any representation of traffic. `City` agents are initialized by reading from the USA_Major_Cities data file.

A `City` is not a `StoppableLocation` and thus it has no network of parked `Truckers`, and a `Trucker` cannot stop at one for a rest during a driving period. However, a `Trucker` will take their home rest at their home `City` without being connected to any network. A `City` has no representation of maximum capacity and thus can have any number of `Truckers` parked at any given time.
 
## GasStation

A `GasStation` is a `StoppableLocation` where trucks can stop for a short rest or to get fuel, but cannot stay for a long rest. Truckers have no serious preference on whether they stop at a `GasStation` vs. a `TruckStop` or `RestArea` because they will only ever stop briefly for a short rest or fuel. `GasStation` agents are initialized by reading from the Allstays data file and selecting those where the number of stops is not listed or is listed as 1 or 0 spaces. `GasStation` agents have an unlimited capacity, meaning that any number of truckers can be refuelling or taking a short rest there at any time. However, due to the nature of how `Trucker` agents choose where to stop, there should rarely be more than one at a time.

## TruckStop

A `TruckStop` is a `StoppableLocation` where trucks can stop for a short rest, long rest, or fuel. Trucks prefer to stop at a TruckStop when possible, as described in the Truck Stop Selection Logic flowchart. `TruckStop` agents are initialized by reading from the Allstays data file and selecting those where the number of stops is listed as 2 or more. 

## RestArea

A `RestArea` is a `StoppableLocation` where trucks can stop for a short rest or long rest. Truckers generally prefer not to stop at a `RestArea`, as described in the Truck Stop Selection Logic flowchart. `RestArea` agents are initialized by reading from the rest_areas data file and assigning a capacity. This behaviour at initialization is described in more detail in the *Parameters* section of the `Main` agent documentation.

## RoadsideTruckStop

A `RoadsideTruckStop` is a `StoppableLocation` generated at a location along the side of the highway where a trucker will stop for a short rest or sleeper rest when necessary. Truckers strongly prefer not to stop at a RoadsideTruckStop and will only do so if no other options are available, as described in the Truck Stop Selection Logic flowchart. `RoadsideTruckStop` agents are generated ad-hoc when needed by a trucker, and deleted when the trucker departs. 

A `RoadsideTruckStop` is generated at the current location when a trucker's hours expire while in detention at a shipper/receiver. This is the only circumstance where stopping at a `RoadsideTruckStop` is *not* considered to be a parking violation. Parking at a `RoadsideTruckStop` in any other circumstance is considered to be a parking violation.

## LocationAlongPath (JHighway)

This class is not an agent, but is worth mentioning for clarity. The JHighway package generates these objects called LocationAlongPath, representing a location that is specifically along the driver's current route (and thus considered to be a potential target). You may see these objects being used in Trucker.alp code. Similarly, you may occasionally see raw use of the com.github.eredekopp.JHighway.Location class -- this is the Location class used in JHighway and is not an agent type; use of this class should be avoided unless necessary to avoid confusion. See the JHighway documentation for more information.

Truckers find locations by looking at the cached JHighway route data, which itself contains LocationAlongPath objects. To use these locations in the model, you must find the associated Location agent for it. This can be easily done through the `main.getLocation` function.

# Handling Locations

Information about Locations is stored in a few different places which are used for different purposes. This section deals with JHighway and GravityModelDistribution which are dependencies of Trucker.alp; you can find more details about them in their specific documentation and the home page of this documentation. 

## Agents

Locations are stored as Agents with their own behaviours and interactions with agents, as described above. These are usually only used when we need to interact directly with the `Location` agent in the model, not so much to get general information about locations. 

## JHighway

Locations are stored in `JHighway` in the form of `JHighway.Location` objects for the purpose of finding stops along the trucker's route. Stops are saved here at model startup with only their location, type, and ID, so that they can be retrieved as an Agent when needed. For more information, see the `JHighway` documentation and the `Routing` section of the `Trucker` agent documentation.

## Quadtree

This is a `LocationQuadTree` object lifted from JHighway. It is a simple quadtree that allows us to efficiently query for cities within a given area, for example in `getRandomCityWithinRange`.

## GravityModelDistribution

This is a `GravityModelDistribution` from the .jar file of the same name. See its documentation for more details -- this allows us to draw random cities from a probability distribution weighted by a combination of their distance from the trucker's current location and their population. 

# Possible Improvements

This is probably more complex than necessary. It's kinda nice to have the different classes for things but we should probably just collapse it down into a single class with a parameter called StopType; or maybe only the 2 classes Location and StoppableLocation. 

`JHighway`, `citiesQuadtree`, and `gravityModelDistribution` contain a fair bit of duplicate information that could be shared amongst them. It's probably not a huge deal given the small-ish number of locations, but could probably be combined into a single tool for better efficiency.