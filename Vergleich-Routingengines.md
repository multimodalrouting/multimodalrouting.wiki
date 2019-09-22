Routing Engine                                                    | Sprache | Profile | API | Elevation | NoGo-points
----------------------------------------------------------------- | ------- | ------- | --- | --------- | -
[Graphhopper](https://github.com/johannesloetzsch/graphhopper)         | Java    | [java class](https://github.com/graphhopper/graphhopper/blob/master/docs/core/create-new-flagencoder.md) […](https://github.com/graphhopper/graphhopper/blob/master/docs/core/weighting.md)        | REST [doc](https://docs.graphhopper.com/) + [java](https://github.com/graphhopper/graphhopper/blob/master/docs/core/low-level-api.md)   | [optional](https://github.com/graphhopper/graphhopper/blob/master/docs/core/elevation.md)        | implement it using a [QueryGraph](https://github.com/graphhopper/graphhopper/blob/master/docs/core/technical.md#42-querygraph) setting [`access=false`](https://github.com/graphhopper/graphhopper/blob/master/docs/core/change-graph.md) for all edges returned by `LocationIndexTree.returnAllResultsWithin`
[Openrouteservice](https://github.com/GIScience/openrouteservice) + [Openrouteservice-App](https://github.com/GIScience/openrouteservice-app) | Java    |         |     | Ja        |
[BRouter](https://github.com/abrensch/brouter)                    | Java    | [wiki](https://github.com/poutnikl/Brouter-profiles/wiki) | [src](https://github.com/abrensch/brouter/blob/master/brouter-server/src/main/java/btools/server/request/ServerHandler.java) | Ja          | Ja
[OpentripPlaner](https://github.com/opentripplanner)              | Java    |         | REST [doc](http://dev.opentripplanner.org/apidoc/1.4.0/) |           | 
[Valhalla](https://github.com/valhalla/valhalla)                  | C++     |         |    |           |
[OSRM](https://github.com/Project-OSRM/osrm-backend)              | C++     |         |    |           |
[pgRouting](https://github.com/pgRouting/pgrouting)               | C++     |         |    |           |
[AccessMap](https://github.com/AccessMap/accessmap) [Unweaver](https://github.com/nbolten/unweaver) | Python  | JSON [networkx](https://github.com/networkx/networkx)       | HTTP (undokumentiert) | Ja |

#### Legende
* `Profile`: Format in dem Routingprofile konfiguriert und übergeben werden. Sind diese flexibel anpassbar?
* `API`: Welche Api besteht um Routen von einer anderen Anwendung aus abzufragen?
* `Elevation`: Wie flexibel kann die Kostenfunktion in Abhängigkeit von der Steigung berechnet werden?
* `NoGo-points`: Können Punkte gesetzt gesetzt werden, die in einem gegebenen Umkreis umgangen werden sollen?

## JS Routing

[Planner.js](https://planner.js.org/)
[geojson-path-finder](https://github.com/perliedman/geojson-path-finder)
