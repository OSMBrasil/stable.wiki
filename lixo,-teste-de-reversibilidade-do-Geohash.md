Se, por questões de legibilidade e organização dos dados, adotarmos o Geohash como coordenada de ponto nas listagens CSV de *nodes*, importante saber qual o tamanho mínimo do Geohash para que seja reversível.

A precisão adotada na preservação digital GeoJSON foi 6 casas demais de latitude e longitude.

geohash_len|  sum_x    |   sum_y   |  avg_diffs   |       avg_diffs_not0     
-----------|-----------|-----------|--------------|---------
9          | 19.687000 | 19.667004 | 0.0000107330|?
10 | 5.011913 | 2.459694 | 0.0000020377|0.0000020912
13 | 0.088912 | 0.090457 | 0.0000000489|?
14 | 0.090775 | 0.090080 | 0.0000000493 | 0.0000005

Rodou com n=1833326 para todos. 

geohash_len|  sum_x   |  sum_y   |  avg_diffs   | n_diffs_not0 |   perc   | avg_diffs_not0 
-----------|----------|----------|--------------|--------------|----------|--------
10         | 5.011913 | 2.459694 | 0.0000020377 |      1786453 | 97.44%   |   0.0000020912
11         | 0.746285 | 0.616193 | 0.0000003716 |      1111317 | 60.62%   |   0.0000006130


```sql
CREATE or replace VIEW vw_point_geohash_diffs AS
SELECT *, abs(orig_x-x) diff_x, abs(orig_y-y) diff_y
FROM (
SELECT orig_x, round(st_x(pt),6) x, orig_y, round(st_y(pt),6) y 
  FROM (
    SELECT osm_id, st_centroid(ST_GeomFromGeoHash( st_geohash(way,11) )) pt, 
           round(st_x(way),6) orig_x, round(st_y(way),6) orig_y
    FROM planet_osm_point -- where osm_id=5916601782
 ) t1
) t2;

-- amostra:
SELECT * FROM vw_point_geohash_diffs 
tablesample BERNOULLI(1);

-- estimativa de erro e precisão:
SELECT n, sum_x, sum_y, round(avg_diffs/2.0,10) as avg_diffs, n_diffs_not0, 
       round(100.0*n_diffs_not0/n,2)||'%' as perc,
       round(avg_diffs_not0/2.0,10) as avg_diffs_not0
FROM ( 
  SELECT count(*) n, sum(diff_x) sum_x, sum(diff_y)  sum_y, 
       avg(diff_x+diff_y)  avg_diffs,
       count(*) FILTER (WHERE diff_x>0 OR diff_y>0) n_diffs_not0,
       avg(diff_x+diff_y) FILTER (WHERE diff_x>0 OR diff_y>0) avg_diffs_not0
  FROM vw_point_geohash_diffs
) t;
-- ... repetir para cada st_geohash(way,R) com R={9,10,11,12,13,14}:
```