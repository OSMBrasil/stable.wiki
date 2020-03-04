
## Consultas e resultados
Verificar pelos IDs de roads (_relation_ é negativo e _way_ é positivo) porque estão aparecendo em mais de uma cidade, já que o algoritmo deveria ter selecionado apenas itens interiores. A Hipotese é que sejam duplicações do osm2pgsql... Mas lembrar que os dados abaixo são de 2018, talvez fossem todos bugs agora já resolvidos.

```sql
select road_osm_id, array_agg(DISTINCT city_osm_id) as cities 
from mvw_osm_city_roads_inside group by 1 having count(*)>1
```
road_osm_id |    city_osm_id's           
------------|------------------
-[8517729](http://osm.org/relation/8517729) | {-[2220787](http://osm.org/relation/2220787)}
-8515404 | {-242476}
-8398396 | {-325845}
-8389278 | {-296771}
-7944972 | {-242352}
-7826608 | {-314620}
...  |...
-5326987 | {-334022}
-5320131 | {-242738,-242531,-242397}
-5317634 | {-334022}
...  |...
-334457 | {-2709162}
28885785 | {-298463,-298442}
28897407 | {-298463,-298442}
...  |...
[616195633](http://osm.org/way/616195633) | {-[2709162](http://osm.org/relation/2709162),-[334457](http://osm.org/relation/334457)}
619555085 | {-298463,-298442}
619555086 | {-298463,-298442}


