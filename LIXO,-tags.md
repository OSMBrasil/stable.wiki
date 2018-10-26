Criar arquivo com contagens das mais frequentes

```sql
SELECT x, count(*) n FROM (
  SELECT jsonb_object_keys(pw.tags) x 
  FROM  planet_osm_ways pw
) t group by 1 
HAVING count(*)>10 
ORDER BY 2 desc,1;
```
RESULTADO:
```
                    x                    |    n    
-----------------------------------------+---------
 building                                | 3609417
 highway                                 | 3444253
 source                                  | 2431350
 name                                    | 1717979
 height                                  | 1517099
 surface                                 | 1024012
 oneway                                  |  689894
 natural                                 |  265175
 waterway                                |  228953
 addr:street                             |  225279
 landuse                                 |  211263
 maxspeed                                |  197234
 lanes                                   |  171482
 addr:housenumber                        |  143310
 leisure                                 |  136290
 ref                                     |  129114
 building:levels                         |  103875
 amenity                                 |   98654
 access                                  |   94474
 addr:city                               |   90239
 service                                 |   89339
 source:name                             |   85281
 layer                                   |   81545
 lit                                     |   71587
 addr:suburb                             |   68996
 addr:postcode                           |   66121
 bridge                                  |   66023
 barrier                                 |   61378
 roof:shape                              |   60447
 operator                                |   49374
 water                                   |   45903
 intermittent                            |   45899
 roof:colour                             |   45780
 horse                                   |   42262
...
 operator:wikidata                       |      12
 passenger_information_display           |      12
 recycling:batteries                     |      12
 sanitary_dump_station                   |      12
 source:leisure                          |      12
 source:spelling                         |      12
 wifi                                    |      12
 addr:door                               |      11
 alt                                     |      11
 alt_name:pt                             |      11
 colonnade:right                         |      11
 contact:google_plus                     |      11
 dance:teaching                          |      11
 department                              |      11
 hazard_prone                            |      11
 hazard_type                             |      11
 highway:2001-2002                       |      11
 horse_scale                             |      11
 incorrect:leisure                       |      11
 nod8                                    |      11
 oneway:cycleway                         |      11
 parts                                   |      11
 path                                    |      11
 rail                                    |      11
 railway:name                            |      11
 railway:ref                             |      11
 recycling:glass_bottles                 |      11
 recycling:newspaper                     |      11
 service:vehicle:brakes                  |      11
 service:vehicle:tyres                   |      11
 shoulder:smoothness                     |      11
 source:maxweight                        |      11
 ur                                      |      11
 vehicle:conditional                     |      11
 wikipedia:es                            |      11
 windows                                 |      11
```