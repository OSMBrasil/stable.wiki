As consultas abaixo permitem avaliar e normalizar nomes de via e códigos de estradas municipais.

```sql
create schema working ;

CREATE VIEW working.vw_osm_roads_names AS
  -- para recuperar nomes de rua ou estrada 
  SELECT DISTINCT  
       tags->>'ref' as ref, 
       CASE WHEN tags->>'ref'!=tags->>'name' THEN tags->>'name' ELSE '' END as name
       -- dispensa coalesce pois "WHEN 1!=NULL THEN 1 ELSE 2" resulta em 2. 
  FROM planet_osm_roads 
  WHERE not(tags?'boundary')
;
CREATE VIEW working.vw_osm_cod_estrada AS
  -- Como não são padronizados, conferir o prefixo municipal conforme st_intersects(geom_segmento,geom_municipio).
  SELECT ref 
  FROM (
    select distinct upper(trim(regexp_split_to_table(ref,'[;/]'))) as ref  
    from working.vw_osm_roads_names
  ) t 
  WHERE ref ~ '^[A-Z]{2,3}\-\d+$'  -- municipais {3,3}
;
-- nomes de via, muitos errados,
-- select DISTINCT name from working.vw_osm_roads_names; -- "salida", "BR-123", 
-- Prospecção de prefixos:
-- select DISTINCT (regexp_split_to_array(name,'\s'))[1] from working.vw_osm_roads_names; -- "salida", "BR-123", 

-- Obtendo pelos pontos:

;
CREATE VIEW working.vw_osm_addrstreet  AS
 SELECT name
   FROM (
     SELECT DISTINCT tags->>'addr:street' AS name 
     FROM planet_osm_point
   ) t 
 WHERE name !~ '\d\d|[;/]' -- evita códigos como br-116 ou "nome; outro nome", etc.
;
 ---- FINAL 
CREATE FUNCTION working.via_name_split(name text) RETURNS text[] AS $f$
  SELECT regexp_match(
    $1, 
	'^(Acesso|Alameda|Alça|Anel|Avenida|Caminho|Córrego|Estrada|Estrada Municipal|Estrada Vicinal|Linha|Ponte|Rodoanel|Rodovia|Rodovia Estadual|Rodovia Municipal|Rodovia Vicinal|Rua|Saída|Trevo|Viaduto|Vicinal|Vila|Al\.?|Av\.?|Avnd\.?|Est\.?|Estr\.?|Pç\.?|Pça\.?|Pnte\.?|R\.?|Rod\.?|Rod\.? vic\.?|Trv\.?|Tv\.?)\s+(.+)$'
	)
$f$ LANGUAGE SQL IMMUTABLE;

CREATE VIEW working.vw_osm_via_name AS  
 SELECT p[1] AS via_name_prefix, p[2] as via_name
 FROM (
   SELECT DISTINCT  working.via_name_split(name) AS p
   FROM  working.vw_osm_addrstreet
   UNION 
   SELECT DISTINCT  working.via_name_split(name)
   FROM working.vw_osm_roads_names 
 ) t
 WHERE p IS NOT NULL;

-- por fim registram-se os nomes novos e velhos, agregando citação de fonte com 
-- SELECT tstore.upsert(via_name,x,y,z) FROM working.vw_osm_via_name;
```

para estudos de segunda palavra no prefixo, "estrada municipal", "estrada vicinal", etc. conferir em 

```sql
CREATE VIEW working.vw_prefix_prospect AS  
 SELECT pref
 FROM (
   select DISTINCT (regexp_split_to_array(name,'\s'))[1]
   from working.vw_osm_roads_names
 ) t(pref)
 WHERE pref !~ '\d'

 UNION 
 
 SELECT pref
 FROM (
   select DISTINCT (regexp_split_to_array(name,'\s'))[1]
   from working.vw_osm_addrstreet
 ) t(pref)
 WHERE pref !~ '\d'
;

select DISTINCT a[2] as second_prefix 
from (
  select DISTINCT regexp_split_to_array(name,'\s') 
  from working.vw_osm_roads_names
) t(a) 
WHERE lower(a[1]) IN ('viaduto', 'ponte', 'saída', 'rua', 'caminho', 'linha', 'acesso', 'avenida', 'estrada', 'rodoanel', 'rodovia', 'vicinal', 'alameda', 'trevo', 'viaduto', 'pnte.', 'r.', 'av.', 'est.', 'rod.', 'ant.', 'rod. vic.', 'al.','pnte', 'r', 'av', 'est', 'rod', 'ant', 'rod. vic', 'al')
;

```