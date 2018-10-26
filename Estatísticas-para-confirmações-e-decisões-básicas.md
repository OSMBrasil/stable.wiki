Estatísticas sobre o [backup definido em `src/prepare01.sh`](https://github.com/OSMBrasil/stable/blob/master/src/prepare01.sh).  Versão atual em [brazil-latest.osm.md](https://github.com/OSMBrasil/stable/blob/master/brazil-latest.osm.md). Scripts SQL:

## Confirmações
Resultados dos relatórios REL1,  REL2 e REL3. Números na forma `1.234.567,00`.

n_nodes  | n_ways  | n_rels |  n_tot_eles  
---------|---------|--------|----------
89.942.954 | 8.335.298 | 151.288 | 98.429.540

n_pts  | n_lns  | n_pgs |  n_tot_geoms  
-------|---------|--------|----------
1.833.326 | **3.869.230** | **4.396.944** |    10.099.500

n_lns_w | n_lns_r | n_lns2  | n_pgs_w | n_pgs_r | n_pgs2  
--------|---------|---------|---------|---------|--------
3.796.335 |   72.895 | **3.869.230** | 4.310.669 |   86.275 | **4.396.944**


```sql
-- REL1:
SELECT n_nodes, n_ways, n_rels, n_nodes+n_ways+n_rels n_tot_eles
FROM (SELECT 
  (select count(*) from planet_osm_nodes) n_nodes -- = 89942954; 
 ,(select count(*) from planet_osm_ways) n_ways -- = 8335298;
 ,(select count(*) from planet_osm_rels) n_rels -- = 151288.
) t;
-- REL2:
SELECT n_pts, n_lns, n_pgs, n_pts+n_lns+n_pgs n_tot_geoms, n_lns_w, n_lns_r, n_lns_w + n_lns_r x
FROM (SELECT 
  (select count(*) from planet_osm_point) n_pts -- = 89942954; 
 ,(select count(*) from planet_osm_line) n_lns -- = 8335298;
 ,(select count(*)  from planet_osm_line where osm_id IN (select id from planet_osm_ways)) n_lns_w --3796335; 
 ,(select count(*)  from planet_osm_line where -osm_id IN (select id from planet_osm_rels)) n_lns_r --72895; 
 ,(select count(*) from planet_osm_polygon) n_pgs -- = 151288.
) t;
-- REL3:
SELECT n_lns_w, n_lns_r, n_lns_w + n_lns_r n_lns2, n_pgs_w, n_pgs_r, n_pgs_w+n_pgs_r n_pgs2
FROM (SELECT 
 (select count(*)  from planet_osm_line where osm_id IN (select id from planet_osm_ways)) n_lns_w --3796335 
 ,(select count(*)  from planet_osm_line where -osm_id IN (select id from planet_osm_rels)) n_lns_r --72895
 ,(select count(*)  from planet_osm_polygon where osm_id IN (select id from planet_osm_ways)) n_pgs_w
 ,(select count(*)  from planet_osm_polygon where -osm_id IN (select id from planet_osm_rels)) n_pgs_r
) t;

```
