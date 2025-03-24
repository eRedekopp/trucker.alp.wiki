# Overview

Locations are agents representing any place where a trucker might park, or might retrieve/deliver a load. These come in a few different varieties. Currently, each location variety is represented by its own agent type. This might end up being a problem if we need to run the model using Anylogic PLE because we have too many agent types, but it's unclear whether that will be a problem.

# Location Types

## Location (abstract class)

This is meant to be an abstract class and shouldn't be used directly. It has a lat, lon, name, and ID number. It also includes some logic for the built-in AnyLogic visualizations as well -- namely `setIsDestination` where a truck can tell the destination when it starts and stops driving toward a location, and `getVisualScale` which tells AnyLogic whether to draw the icon as extra big (if it is being targeted by at least one truck and this behaviour is enabled in the UI) or as normal size.

## StoppableLocation (abstract class)

This is meant to be an abstract class and shouldn't be used directly. It inherits from `Location` but adds a couple of extra details: a new parameter called `capacity` representing the maximum number of truckers who can be parked there at any time, and a network containing all the currently-parked trucks. Trucks connect to this network when they arrive at a StoppableLocation and disconnect when they leave. 

## City

A `City` is a `Location` where trucks can deliver or retrieve a load and nothing else. To deliver or retrieve a load, a trucker drives to the `City`'s (lat, lon) coordinates and stops. There is no representation of driving to a specific warehouse, nor is there any representation of traffic. `City` agents are initialized by reading from the USA_Major_Cities data file.

Truckers do not consider cities to be places where they can sleep or rest, and they do not have a network connecting currently-parked `Trucker`s. However, a trucker will sleep in a city if their hours expire while they are in detention. This behaviour is described in more detail in the `Trucker` agent documentation.

## GasStation

A `GasStation` is a `StoppableLocation` where trucks can stop for a short rest or to get fuel, but cannot stay for a long rest. `GasStation` agents are initialized by reading from the Allstays data file and selecting those where the number of stops is not listed or is listed as 1 or 0 spaces. 

## TruckStop

A `TruckStop` is a `StoppableLocation` where trucks can stop for a short rest, long rest, or fuel. Trucks prefer to stop at a TruckStop when possible, as described in the Truck Stop Selection Logic flowchart. `TruckStop` agents are initialized by reading from the Allstays data file and selecting those where the number of stops is listed as 2 or more. 

## RestArea

## RoadsideTruckStop

## LocationAlongPath (JHighway)

# Handling Locations