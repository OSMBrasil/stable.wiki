

```sql
---- Curitiba from planet_osm:

CREATE VIEW vw_curitiba_vias AS
  SELECT osm_id, osm_id2, 'road' as tp, tags->>'name' as name, way
  FROM  planet_osm_roads 
  WHERE osm_id IN (
    select osm_id from  stable.city_test_inside 
    where city_id=297514
  ) and tags->>'name' > ''
  ORDER BY 1,3,2,4
;

-- nomes de via:
SELECT name, array_agg(DISTINCT osm_id order by osm_id) osm_ids 
FROM vw_curitiba_vias group by 1 order by 1
;
```
