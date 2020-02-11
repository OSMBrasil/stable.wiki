## Exemplo de RR-BoaVista
Pelo [datasets.ok.org.br/city-codes](http://datasets.ok.org.br/city-codes) temos confirmação de que o código IBGE é 1400100 e a entrada Wikidata é [Q181056](http://wikidata.org/entity/Q181056#P402), onde fica destacado que o [OSM-relation-ID é 326286](https://www.openstreetmap.org/relation/326286). Ainda assim, convém no SQL conferir se não existem outros polígonos de _boundary:administrative_ com mesmo código IBGE. Se fossemos recuperar direto pelo OSM-relation-ID da Wikidata, convém lembrar que é negativo na representação `osm_id`. Outro problema é que queremos o "polígono puro", mas a relation inclui o ponto do _admin_centre_ (falta conferir se (conforme [[Do zero]]) o `osm2pgsql` separou as duas coisas (geometria pura de ST_Polygon).

```sql
 SELECT osm_id, ST_GeometryType(way) as geom_type, tags 
 FROM planet_osm_polygon 
 WHERE tags->>'boundary'='administrative' and tags->>'IBGE:GEOCODIGO'='1400100';
```

A listagem confirma apenas um item e com o perfil esperado.
