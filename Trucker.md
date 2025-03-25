# Overview

The `Trucker` agent represents a single truck driver hauling loads across the simulation area. This class contains most of the heaviest business logic in this model, and is perhaps a little bit intimidating due to its large size. This document aims to explain the `Trucker` agent as well as possible and demonstrate that it's really not so bad.

At its core, a `Trucker` simply alternates between different sub-states of *Driving* and *Stationary*. Trucks drive between randomly assigned destinations, stopping for breaks along the way to comply with regulations. Different types of destination have different properties such as its effect on the driver or the length of the stay there, but essentially they all serve as a place for a `Trucker` to stay for some stretch of time before starting to drive again. 

Essentially everything of consequence happens at the points where a `Trucker` starts or stops driving. The only exception to this is when the clock hits midnight and every `Trucker` logs their duty hours in the past 24 hours no matter their current state. 

# Initialization

At startup, the `Trucker` agents are created and each calls its `initialize` function. This assigns them a random home city, creates a `Storyteller` agent to keep track of their events, and sets its route provider to the global `JHighwayRouteProvider` instance (see `Main` agent documentation for more on JHighway).

Each agent starts the simulation in their home city and takes a home rest before starting their first driving period. This amount of time is generated differently than it typically is when a `Trucker` arrives at home for a home rest -- namely, it has higher mean and stdev in its distribution. By spreading out agent start times, we hope to reduce the amount of burn-in time required (though we've never actually tested whether this is true).

# Main Behaviour Loop

There are two broad loops that drive trucker behaviour. The simpler of these is the `Loaded`/`Unloaded` loop. A trucker is assigned destinations where they will pick up or drop off their next load. They alternate between `Loaded` (carrying a trailer to a receiver) and `Unloaded` (empty and travelling to a shipper to get a new load) constantly throughout the simulation. More complex is the `Driving`/`Stationary` loop, where the trucker drives toward their current destination while stopping along the way to comply with regulations. This involves some fairly complex decision processes which are explained below.

A `Trucker` lives a Sisyphean existence in which they can only ever be doing one of the following things:
* *Home Rest*: At home, resting before starting another driving period.
* *Detention*: At a shipper/receiver, waiting to start driving toward their next destination.
* *Resting*: At a StoppableLocation (see `Location` agent documentation) resting before driving again in order to comply with regulations.
* *Driving*: On the road heading toward the next stop in their journey.

## Destinations

This behaviour is illustrated in the DestinationSelectionLogic flowchart in the private Google Drive folder for this project.

Truckers are always assigned their next city randomly, other than when they are told to go home for home rest. There are two different ways that these random cities are drawn:

* When the `Trucker` is `Loaded`, we use the gravity model found in the `Main` agent. This will assign a new city randomly, weighted by a combination of each city's population and distance from the `Trucker`'s current position. See the `Main` agent documentation for more on the gravity model.
* When the `Trucker` is `Unloaded`, we don't want them to have to drive too far to find their next load. Before selecting a random city, we first draw a random number to decide whether the new load can be found in the current city with probability `probShipperIsInSameCityAsReceiver`. If yes, the driver instantaneously arrives at the same destination again (i.e. *technically* starts and then stops driving, but drives for 0 distance) to pick up a new load. If no, then randomly select any city within `maxMilesToShipper` miles and pick up our load from there.

### Home Rest

If home rest is enabled in the experiment parameters, then `Trucker` agents will periodically return home for an extended rest, known as a home rest. When getting their next destination in the `Loaded` state, `Trucker` agents will first check how long it's been since they started their current driving period. If they are within within 48 hours of `targetDaysInDrivingPeriod`, they are told to deliver the load to their home city instead of randomly drawing a new one. This behaviour is not possible when the `Trucker` is `Unloaded`; instead they will go get a new load before deciding to drive home. 

## Stop Selection

This behaviour is illustrated in the TruckStopSelectionLogic flowchart in the private Google Drive folder for this project. The stop selection logic is critical to the model's behaviour, as it is a key driver of when/how truck stops become crowded with drivers. 

## Rest Selection

## Fuelling

# Stops

## Inquiries

## Networks

## Rest Credit

# Routing

# Possible Improvements

Rather than starting to drive home if we're within 48 hours of `targetDaysInDrivingPeriod`, we should have a parameter that defines when we decide to start driving home and take the 48 hour thing out.