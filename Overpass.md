[doc](https://wiki.openstreetmap.org/wiki/Overpass_turbo)

# Examples

### [Public Transport](http://overpass-turbo.eu/s/Mgx)

```
area[name="Dresden"];
nwr(area)[public_transport=stop_position];

out;
{{style:
node{color:purple; fill-opacity:0.1; fill-color:gray;}
node[wheelchair=yes]{color:green}
node[wheelchair=limited]{color:yellow;}
node[wheelchair=no]{color:red;}
}}
```