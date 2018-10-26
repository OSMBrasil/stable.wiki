Welcome to the stable wiki!

Por hora apelas "lixo" com lembretes.

## Lembretes carga inicial e testes

* gerar certificado digital com hash dos cartórios brasileiros: parece que ficou confirmado que é o SHA256d (double SHA256). Como o próprio *git* já faz SHA1, haverão dois certificados.

* importante registrar simultaneamente o IBGE mais atual e em GeoJSON, visto que a distribuição oficial IBGE só usa shape, e pode sair do ar.
 
* validar municípios contra polígonos IBGE oficiais: comparar por percentual de área em sobreposição e grau de simplificação para se chegar em equivalência.

* nas coberturas poligonais incluir TopoJSON das geometrias simplificadas: permite formalizar as relações topológicas entre municípios. Gerar com PostGIS após organizar internamente os dados (ver [ST_CreateTopoGeo](http://postgis.net/docs/manual-dev/ST_CreateTopoGeo.html), 
[OSGEO UsersWiki](https://trac.osgeo.org/postgis/wiki/UsersWikiCreatingTopoGeometryObjects), [mathieu's clean road](http://blog.mathieu-leplatre.info/use-postgis-topologies-to-clean-up-road-networks.html), etc.).

## Arquivo morto, scripts fora de uso

```sh
psql -d osm_br -c 'CREATE EXTENSION postgis; CREATE EXTENSION hstore;'
osm2pgsql -E 4326 -c -d osm_redir -U postgres -W -H localhost -P 5432   --slim --hstore brazil-latest.osm.pbf
```
