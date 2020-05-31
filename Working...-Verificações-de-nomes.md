As consultas abaixo permitem avaliar e normalizar nomes de via e códigos de estradas municipais.

```sql
create schema working ;

CREATE VIEW working.vw_osm_roads_names
  -- para recuperar nomes de rua ou estrada 
  SELECT DISTINCT  
       tags->>'ref' as ref, 
       CASE WHEN tags->>'ref'!=tags->>'name' THEN tags->>'name' ELSE '' END as name
       -- dispensa coalesce pois "WHEN 1!=NULL THEN 1 ELSE 2" resulta em 2. 
  FROM planet_osm_roads 
  WHERE not(tags?'boundary')
;

CREATE VIEW working.vw_osm_cod_estrada_municipal
  -- Códigos de 3 letras como "ERS-591", que designam estradas municipais (conforme st_intersects(geom,municipio)).
  SELECT  substr(  trim(regexp_split_to_table(tags->>'ref', ';')) , 1, 3) as ref, count(*) n
     -- , array_agg(distinct funcao_cata_municipio do geom)
  FROM planet_osm_roads 
  WHERE not(tags?'boundary') AND tags->>'ref' ~* '^[a-z][a-z][a-z]\-\d'
  GROUP BY 1
  ORDER BY 1
;
```