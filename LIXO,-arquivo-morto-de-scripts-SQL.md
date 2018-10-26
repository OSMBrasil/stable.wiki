
## Testes1

```SQL

select st_geohash(ST_Point(lon/10000000.0,lat/10000000.0),9) 
from planet_osm_nodes  limit 10;
```

