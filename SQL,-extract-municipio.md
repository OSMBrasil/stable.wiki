Todos os municípios podem ser exportados a partir da carga do "planet", usando o aplicativo de terminal `osm2pgsql`, conforme descrito em [[Do zero]]. A seguir exemplos de localização e verificação, garantindo a qualidade da extração.

## Exemplo de RR-BoaVista no stable 2018 JSON
Pelo [datasets.ok.org.br/city-codes](http://datasets.ok.org.br/city-codes) temos confirmação de que o código IBGE é 1400100 e a entrada Wikidata é [Q181056](http://wikidata.org/entity/Q181056#P402), onde fica destacado que o [OSM-relation-ID é 326286](https://www.openstreetmap.org/relation/326286). Ainda assim, convém no SQL conferir se não existem outros polígonos de _boundary:administrative_ com mesmo código IBGE. Se fossemos recuperar direto pelo OSM-relation-ID da Wikidata, convém lembrar que é negativo na representação `osm_id`. Outro problema é que queremos o "polígono puro", mas a relation inclui o ponto do _admin_centre_ (falta conferir se o `osm2pgsql` separou as duas coisas (geometria pura de ST_Polygon).

```sql
 SELECT osm_id, ST_GeometryType(way) as geom_type, tags 
 FROM planet_osm_polygon 
 WHERE tags->>'boundary'='administrative' and tags->>'IBGE:GEOCODIGO'='1400100';
```

A listagem confirma apenas um item e com o perfil nas tags e na identificação (`osm_id = -326286`) conforme esperado.

Bom lembrar também que no Brasil todos os seus ~5,5 mil municípios são _admin_level:8_. Assim um jeito simples de conferir se estão todos lá e sem duplicação é:

```sql
CREATE VIEW vw_planet_osm_polygon_count_city  AS
 SELECT tags->>'IBGE:GEOCODIGO' as ibge_code, ST_GeometryType(way) as geom_type, count(*) n
 FROM planet_osm_polygon 
 WHERE tags->>'boundary'='administrative' AND tags->>'admin_level'='8' AND tags?'IBGE:GEOCODIGO'
 GROUP BY 1,2
 ORDER BY 1,2
;
SELECT count(*) FROM vw_planet_osm_polygon_count_city; --  5570
SELECT *  FROM vw_planet_osm_polygon_count_city WHERE n>1; --  0 rows
```
Ok está consistemte.

## Exemplo de RR-BoaVista no stable 2020 hstore
Para o caso de não se ter adotado a conversão (recomendada) de HStore para JSONb, e aproveitando dados de 2020 para comparar com 2018.

```sql
 SELECT osm_id, ST_GeometryType(way) as geom_type, tags 
 FROM planet_osm_polygon 
 WHERE tags->'boundary'='administrative' and tags->'IBGE:GEOCODIGO'='1400100';
-- ok confirmado osm_id -326286

CREATE VIEW vw_planet_osm_polygon_count_city  AS
 SELECT tags->'IBGE:GEOCODIGO' as ibge_code, ST_GeometryType(way) as geom_type, count(*) n
 FROM planet_osm_polygon 
 WHERE tags->'boundary'='administrative' AND tags->'admin_level'='8' AND tags?'IBGE:GEOCODIGO'
 GROUP BY 1,2
 ORDER BY 1,2
;
SELECT count(*) FROM vw_planet_osm_polygon_count_city; --  mudou de 5570 para 5568
SELECT *  FROM vw_planet_osm_polygon_count_city WHERE n>1; --  0 rows
```
A mudança se refere ao balanço final de exclusões/inclusões oficiais de municípios no Brasil (? conferir!).

## Polígono as-is e simplificado GeoJSON do município

O mais importante, por fim, é publicar o polígono do município no _git_ conforme [formato mais recomendado](https://macwright.org/2015/03/23/geojson-second-bite.html). Já temos a tabela e o osm_id, portanto basta exportar o resultado de [ST_AsGeoJSON()](https://postgis.net/docs/ST_AsGeoJSON.html) do polígono.

```sql
 SELECT ST_AsGeoJSON(way,7) as municipio_326286_geojson
 FROM planet_osm_polygon 
 WHERE osm_id=-326286;
```

O limite no número de casas decimais se justifica por [seu significado](https://gis.stackexchange.com/a/8674/7505), ou seja, não precisamos mais que um metro de precisam nos limites de município, já que nem os limites dados por hidrografia ou por definição oficial (IBGE) chega a ter essa precisão. Pode-se testar a sensibilidade da geometria por:
```sql
 SELECT ST_AsGeoJSON(way,7)=ST_AsGeoJSON(way,9) AS compare FROM planet_osm_polygon WHERE osm_id=-326286;
```
Por fim, a simplificação dos pontos preservando a geometria original confere também estabilidade adicional. O melhor algoritmo para isso é [ST_SimplifyPreserveTopology(way,tol)](https://postgis.net/docs/ST_SimplifyPreserveTopology.html). A verificação de sensibilidade ao parâmetro *tol*, entretanto, deve ser realizada com [ST_Equals(g_original,g_simplificada)](https://postgis.net/docs/ST_Equals.html), não com `=`, conforme [esta aqui](https://gis.stackexchange.com/q/350299/7505)... Portanto devemos exportar como **geometria stable**:

```sql
 SELECT ST_AsGeoJSON( ST_SimplifyPreserveTopology(way,0), 7 ) geom 
 FROM planet_osm_polygon WHERE osm_id=-326286;
```

**Verificando a sensibilidade** em todas as geometrias de municípios do Brasil, nos parâmetros *$digs* e *$tol*:
```sql
 SELECT  ST_AsGeoJSON(way,$digs)=ST_AsGeoJSON(way,9) as geojs_cmp, 
         ST_Equals( way, ST_SimplifyPreserveTopology(way,$tol) ) as simp_cmp, 
         count(*) n
 FROM planet_osm_polygon 
 WHERE tags->'boundary'='administrative' AND tags->'admin_level'='8' AND tags?'IBGE:GEOCODIGO'
 GROUP BY 1,2
 ORDER BY 1,2
```
* Zero ocorrências para ambos: `$digs=7` e `$tol=0`
* Limite, onde começam a haver ocorrências: `$digs=6` (mais de 90%) e `$tol=0.00000000001` (menos de 50%).

Portanto os parâmetros escolhidos (7 e 0) são adequados para o presente e o futuro. Outra opção segura seria adotar `$tol=0.000000000005` para reduzir sensibilidade a "falsas modificações" na geometria.
