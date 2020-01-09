Lembretes

```sql
CREATE VIEW stable.vw1_ptof_pr_curitiba AS
 SELECT n.osm_id,
    n.way AS geom,
    st_geohash(n.way, 11) AS geohash,
    n.tags
   FROM planet_osm_point n,
    ( SELECT planet_osm_polygon.way AS geom
           FROM planet_osm_polygon
          WHERE planet_osm_polygon.osm_id = -297514) t
  WHERE n.way && t.geom AND st_contains(t.geom, n.way) AND n.tags?'addr:street' AND n.tags?'addr:housenumber'
UNION
 SELECT n.osm_id,
    st_centroid(n.way) AS geom,
    st_geohash(st_centroid(n.way), 11) AS geohash,
    n.tags || jsonb_build_object('area_m2', round(st_area(n.way::geography, true))) AS tags
   FROM planet_osm_polygon n,
    ( SELECT planet_osm_polygon.way AS geom
           FROM planet_osm_polygon
          WHERE planet_osm_polygon.osm_id = '-297514'::integer) t
  WHERE n.way && t.geom AND st_contains(t.geom, n.way) AND n.tags ? 'addr:street' AND n.tags ?'addr:housenumber';



create view stable.vw3_ptof_pr_curitiba as
 SELECT vw2_ptof_pr_curitiba.geohash,
    vw2_ptof_pr_curitiba.logradouro,
    vw2_ptof_pr_curitiba.numero,
    vw2_ptof_pr_curitiba.cep
   FROM stable.vw2_ptof_pr_curitiba
  WHERE NOT (substr(vw2_ptof_pr_curitiba.geohash, 1, 8) IN ( SELECT substr(vw2_ptof_pr_curitiba_1.geohash, 1, 8) AS substr
           FROM stable.vw2_ptof_pr_curitiba vw2_ptof_pr_curitiba_1
          GROUP BY (substr(vw2_ptof_pr_curitiba_1.geohash, 1, 8))
         HAVING count(*) > 1 AND array_length(array_distinct_sort(array_agg(vw2_ptof_pr_curitiba_1.numero)), 1) = 1))
  ORDER BY vw2_ptof_pr_curitiba.geohash
;
```