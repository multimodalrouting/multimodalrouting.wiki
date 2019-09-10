Routing Engine                                                    | Sprache | NoGo-points | Profile | Elevation | API
----------------------------------------------------------------- | ------- | ----------- | ------- | --------- | -
[Openrouteservice](https://github.com/GIScience/openrouteservice) | Java    |             |         | Ja        |
[Graphhopper](https://github.com/graphhopper/graphhopper)         | Java    |             |         | Ja          | 
[BRouter](https://github.com/abrensch/brouter)                    | Java    | Ja          | [wiki](https://github.com/poutnikl/Brouter-profiles/wiki) | Ja          | [src](https://github.com/abrensch/brouter/blob/master/brouter-server/src/main/java/btools/server/request/ServerHandler.java)
[OpentripPlaner](https://github.com/opentripplanner)              | Java    |             |         |           | REST [doc](http://dev.opentripplanner.org/apidoc/1.4.0/)
[Valhalla](https://github.com/valhalla/valhalla)                  | C++     |             |         |           |
[OSRM](https://github.com/Project-OSRM/osrm-backend)              | C++     |             |         |           |
[pgRouting](https://github.com/pgRouting/pgrouting)               | C++     |             |         |           |
[AccessMap](https://github.com/AccessMap/accessmap) [Unweaver](https://github.com/nbolten/unweaver) | Python  |             | JSON [networkx](https://github.com/networkx/networkx)       | Ja | HTTP

#### Legende
* `NoGo-points`: Können Punkte gesetzt gesetzt werden, die in einem gegebenen Umkreis umgangen werden sollen?
* `Profile`: Format in dem Routingprofile konfiguriert und übergeben werden. Sind diese flexibel anpassbar?
* `Elevation`: Wie flexibel kann die Kostenfunktion in Abhängigkeit von der Steigung berechnet werden?
* `API`: Welche Api besteht um Routen von einer anderen Anwendung aus abzufragen?