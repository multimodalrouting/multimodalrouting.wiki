# Installation

https://wiki.openstreetmap.org/wiki/PostGIS/Installation

## NixOS

*/etc/nixos/configuration.nix*
```nix
  ## https://nixos.wiki/wiki/PostgreSQL                                                                                                                                   
  services.postgresql = {                                                                                                                                                 
    enable = true;                                                                                                                                                        
    extraPlugins = with pkgs.postgresqlPackages; [postgis];                                                                                                               
    enableTCPIP = true;                                                                                                                                                   
    authentication = pkgs.lib.mkOverride 10 ''                                                                                                                            
      local all all trust                                                                                                                                                 
      host all all ::1/128 trust                                                                                                                                          
    '';                                                                                                                                                                   
    initialScript = pkgs.writeText "backend-initScript" ''                                                                                                                
      CREATE EXTENSION postgis;                                                                                                                                           
      CREATE EXTENSION postgis_topology;                                                                                                                                  
      CREATE ROLE osm WITH LOGIN PASSWORD 'osm' CREATEDB;                                                                                                                 
      CREATE DATABASE osm;                                                                                                                                                
      GRANT ALL PRIVILEGES ON DATABASE osm TO osm;                                                                                                                        
    '';                                                                                                                                                                   
  };                                                                                                                                                                       
```

# Import of OSM data

## Imposm3

[shell.nix](https://github.com/omniscale/imposm3/pull/207)

https://imposm.org/docs/imposm3/latest/tutorial.html#preparation

### mapping

Only import a subset of the dataset:

 https://imposm.org/docs/imposm3/latest/mapping.html#tags

## Osmosis

[Installation](https://wiki.openstreetmap.org/wiki/Osmosis/Installation#Building_from_source)

```sh
bzcat sachsen-latest.osm.bz2 | package/bin/osmosis --rx /dev/stdin --write-pgsql host=127.0.0.1 database=osm user=osm password=osm 
```

# [Spatial Indexing for OSM in PostGIS](http://slides.com/fxku/sotm19)