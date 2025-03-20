# Trucker.alp

Trucker.alp is an AnyLogic model along with some supporting software. It is an initial proof-of-concept model in which truckers move through real GIS space, and stop at truck stops and cities corresponding to real locations.

This wiki describes the model logic and provides a guide to understanding and stepping through the .alp file in AnyLogic.

# Running the model

## AnyLogic

The main model implementation lives in the file *Trucker.alp*. The model is currently not runnable in Anylogic PLE due to the number of different agent types, however this could be fixed relatively easily in the future by collapsing down the *Location* class tree into only one type. Production runs of this model will only be possible using Anylogic Professional because they will certainly need to be exported and run on an external server with a number of agents too large for PLE. 

## Dependencies

### Java Archives

Trucker.alp depends on the following .jar files. They must be present in the same folder as Trucker.alp when running the model. These .jar files are included with the git repository, and copies can also be found on the private Google Drive folder for this project. Note that the version numbers may change in the future -- I will try to keep them up-to-date here but might forget.

* GravityModelDistribution-1.0.2.jar
* jhighway-0.0.1.jar
* graphhopper-map-matching-8.0.jar

### GraphHopper

All routing in the model is done via GraphHopper by way of JHighway. TODO finish this section
