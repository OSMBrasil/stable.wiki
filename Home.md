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
## etc

* LICENSE.md é copia de https://opendatacommons.org/files/2018/02/odbl-10.txt

* Bons guias para comandos gits básicos de quem faz *pull request* neste repositório git: [commandlinegit](https://dont-be-afraid-to-commit.readthedocs.io/en/latest/git/commandlinegit.html) [syncing-a-fork](https://help.github.com/articles/syncing-a-fork/) [stackexchange.com/questions/28998](https://webapps.stackexchange.com/questions/28998/how-do-you-update-a-github-repo-fork-in-the-web-interface).

* modelo de dados no osm2pgpsql ver https://wiki.openstreetmap.org/wiki/Osm2pgsql/schema

* Operador fundamental para a seleção de dados: https://postgis.net/docs/ST_Contains.html com função adaptada para uso do código IBGE do município ou código "Q" Wikidata. A função apenas retorna geometria para ser usada com `&&` e ST_Contais(municipio,geom).

* ... Questão da geometria oficial do município. Decidir se separa ou não o ponto central, pois ideal é geometria de contorno simples. Depois o ponto é acrescentado na lista de pontos com tag IBGE e Wikidata.

* Questão da eleição dos [tipos de relação](https://wiki.openstreetmap.org/wiki/Types_of_relation) a manter no *stable*.

* Questão da unicidade em tipos e Wikidata ... "[discussed at the OSM's Tagging Forum](https://lists.openstreetmap.org/pipermail/tagging/2018-August/038277.html), the tag-type is a foundation to the wikidata  attribution decision. It must be included in the statistics and analysis".

