# Overview

Locations are agents representing any place where a trucker might park, or might retrieve/deliver a load. These come in a few different varieties. Currently, each location variety is represented by its own agent type.

# Location (base)

This is meant to be an abstract class (not possible with AnyLogic agents) and shouldn't be used directly. It has a lat, lon, name, and ID number. It also includes some logic for the built-in AnyLogic visualizations as well -- namely `setIsDestination` where a truck can tell the destination when it starts and stops driving toward a location, and `getVisualScale` which tells AnyLogic whether to draw the icon as extra big (if it is being targeted) or as normal size.

# City

A city is a place where trucks can deliver or retrieve a load and nothing else. Truckers do not consider cities to be places where they can sleep or rest. However, a trucker will sleep in a city if their hours expire while they are in detention. This behaviour is described in more detail in the `Trucker` agent documentation.