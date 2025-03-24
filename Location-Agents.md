# Overview

Locations are agents representing any place where a trucker might park, or might retrieve/deliver a load. These come in a few different varieties. Currently, each location variety is represented by its own agent type. This might end up being a problem if we need to run the model using Anylogic PLE with any regularity, but it's unclear how often this will be an issue.

# Location (base)

This is meant to be an abstract class and shouldn't be used directly. It has a lat, lon, name, and ID number. It also includes some logic for the built-in AnyLogic visualizations as well -- namely `setIsDestination` where a truck can tell the destination when it starts and stops driving toward a location, and `getVisualScale` which tells AnyLogic whether to draw the icon as extra big (if it is being targeted by at least one truck and this behaviour is enabled in the UI) or as normal size.

# City

A city is a place where trucks can deliver or retrieve a load and nothing else. To deliver or retrieve a load, a trucker drives to the city's (lat, lon) coordinates and stops. There is no representation of driving to a specific warehouse within a city, nor is there any representation of traffic on a city's freeways. Cities do not use a network to connect currently-parked trucks, however, because the true behaviour is assumed to be that truckers go to different locations within the city and rarely interact at a shipper/receiver.

Truckers do not consider cities to be places where they can sleep or rest. However, a trucker will sleep in a city if their hours expire while they are in detention. This behaviour is described in more detail in the `Trucker` agent documentation.

# 