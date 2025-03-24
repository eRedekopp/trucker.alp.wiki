# Overview

The `Trucker` agent represents a single truck driver hauling loads across the simulation area. This class contains most of the heaviest business logic in this model, and is perhaps a little bit intimidating due to its large size. This document aims to explain the `Trucker` agent as well as possible and demonstrate that it's really not so bad.

At its core, a `Trucker` simply alternates between different sub-states of *Driving* and *Stationary*. Trucks drive between randomly assigned destinations, stopping for breaks along the way to comply with regulations. Different types of destination have different properties such as its effect on the driver or the length of the stay there, but essentially they all serve as a place for a `Trucker` to stay for some stretch of time before starting to drive again. 

Essentially everything of consequence happens at the points where a `Trucker` starts or stops driving. The only exception to this is when the clock hits midnight and every `Trucker` logs their duty hours in the past 24 hours no matter their current state. 

# Initialization

# Main Behaviour Loop

## Destinations

## Stop Selection

## Rest Selection

## Fuelling

# Stops

## Inquiries

## Networks

## Rest Credit

# Routing
