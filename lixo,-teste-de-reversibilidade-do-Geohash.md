Se, por questões de legibilidade e organização dos dados, adotarmos o Geohash como coordenada de ponto nas listagens CSV de *nodes*, importante saber qual o tamanho mínimo do Geohash para que seja reversível.

A precisão adotada na preservação digital GeoJSON foi 6 casas demais de latitude e longitude.

```sql
CREATE VIEW vw_point_geohash_diffs AS
SELECT *, abs(orig_x-x) diff_x, abs(orig_y-y) diff_y
FROM (
SELECT orig_x, round(st_x(pt),6) x, orig_y, round(st_y(pt),6) y 
  FROM (
    SELECT osm_id, st_centroid(ST_GeomFromGeoHash( st_geohash(way,13) )) pt, 
           round(st_x(way),6) orig_x, round(st_y(way),6) orig_y
    FROM planet_osm_point -- where osm_id=5916601782
 ) t1
) t2;

SELECT * FROM vw_point_geohash_diffs LIMIT 10;
-- demora:
SELECT count(*) n, sum(diff_x) sum_x, sum(diff_y)  sum_y  FROM vw_point_geohash_diffs;

```