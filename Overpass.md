[doc](https://wiki.openstreetmap.org/wiki/Overpass_turbo)

# Examples

### [Public Transport](http://overpass-turbo.eu/s/MgZ)

```
area[name="Dresden"]->.city;
nwr(area.city)[operator="DVB"]->.connections;

relation.connections[route=bus]; (._;>;)->.bus;
way.connections[railway=tram]; (._;>;)->.tram;

(.tram; .bus;);

out;
{{style:
/** other **/
node{opacity:0;fill-opacity:0;}
/** bus **/
way,relation{color:gray;}
/** train+tram **/
way[railway]{color:black;}
/** stops **/
node[public_transport=stop_position]{opacity:1;fill-opacity:0.3;}
node[!wheelchair]{color:purple;fill-color:purple;}
node[wheelchair=yes]{color:green;fill-color:green;}
node[wheelchair=limited]{color:yellow;fill-color:yellow;}
node[wheelchair=no]{color:red;fill-color:red;}
}}
```