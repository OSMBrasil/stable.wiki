A tabela primária de identificação de municípios é a http://datasets.ok.org.br/city-codes
A partir dela simplesmente verificamos se há ou não consistência no OSM. A contagem de 5570 mostra que sim, há consistência.

```sql
CREATE SCHEMA IF NOT EXISTS stable; -- OSM BR Stable

-- os códigos IBGE de municipio são prefixados pela UF:
SELECT substr("idIBGE"::text,1,2) uf, count(*) n 
FROM mvw_br_city_codes group by 1 order by 1;

-- ... mas cuidado, os prefixos não podem ser cortados:
SELECT count(*) as duplicacoes, avg(n) multiplicidade_media 
FROM( 
  SELECT substr("idIBGE"::text,2,5)::int, count(*) n 
  FROM mvw_br_city_codes group by 1 having count(*)>2
) t; --       395 |   3.46 

SELECT count(*) 
FROM planet_osm_rels  
WHERE tags->>'IBGE:GEOCODIGO' IN (
 SELECT "idIBGE"::text from mvw_br_city_codes
); -- =  5570  -- indiferente AND tags->>'type'='boundary'

SELECT count(*) n, tags->>'admin_level' admin_level, 
       length(tags->>'IBGE:GEOCODIGO') cod_len
FROM planet_osm_rels 
WHERE tags->>'IBGE:GEOCODIGO' IN (
 SELECT "idIBGE"::text from mvw_br_city_codes
) GROUP BY 2,3
; -- =  5570 | 8 | 7

SELECT count(*) n, tags->>'admin_level' admin_level, 
       length(tags->>'IBGE:GEOCODIGO') cod_len
FROM planet_osm_polygon 
WHERE tags->>'IBGE:GEOCODIGO' IN (
 SELECT "idIBGE"::text from mvw_br_city_codes
) GROUP BY 2,3
; -- =  5570 | 8 | 7;     1 | NULL | 7.

CREATE or replace FUNCTION stable.getgeom_city(
  p_cod_ibge text  -- código IBGE do município. Completo ou parcial.
) RETURNS geometry AS $f$
 SELECT way
 FROM planet_osm_polygon
 WHERE tags->>'admin_level'='8' AND  CASE
  WHEN substr(p_cod_ibge,1,1)='Q' THEN p_cod_ibge=tags->>'wikidata' 
  WHEN substr(p_cod_ibge,3,1) IN (':','-',';') THEN (
    SELECT "idIBGE"::text FROM mvw_br_city_codes 
    WHERE upper(substr(p_cod_ibge,1,2))=state AND substr(lower(p_cod_ibge),4)="lexLabel"
  ) = tags->>'IBGE:GEOCODIGO'
  WHEN length(p_cod_ibge)=7 THEN p_cod_ibge=tags->>'IBGE:GEOCODIGO'
  ELSE p_cod_ibge::bigint = (tags->>'IBGE:GEOCODIGO')::bigint
  END
$f$ LANGUAGE SQL IMMUTABLE;
/*- - 
 select length( stable.getgeom_city('4304408')::text );
 select length( stable.getgeom_city('RS:canela')::text );
 select length( stable.getgeom_city('Q995318')::text );
 select length( stable.getgeom_city('0004304408')::text );
*/
```

## Teste da geometria
Conferir validade das áreas (buscar tabelas do IBGE e Embrapa) e uso de pontos interiores (conversão GeoJSON deveria excluir o ponto interior).