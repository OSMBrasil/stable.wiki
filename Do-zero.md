
Passo a passo para fazer carga ou manutenção do *stable*.

## Base de dados
Supondo o uso de `ssh`  num servidor UBUNTU 18 LTS.

```sh
# after wget to /root/sandbox/brazil-latest.osm.pbf
# after copy/paste this script replacing the myPassword to the real password

psql postgres://postgres:myPassword@localhost -c "CREATE DATABASE osm_stable_br;"

git clone https://github.com/OSMBrasil/stable.git
cd stable

psql postgres://postgres:myPassword@localhost/osm_stable_br  \
     -c "CREATE EXTENSION IF NOT EXISTS hstore; CREATE EXTENSION IF NOT EXISTS postgis;"

osm2pgsql -E 4326 -c -d osm_stable_br -U postgres -W -H localhost --slim --hstore \
   --extra-attributes --hstore-add-index --multi-geometry --number-processes 4 \
   --style /usr/local/share/osm2pgsql/empty.style \
   /root/sandbox/brazil-latest.osm.pbf
```
Depois do comando `osm2pgsql`  (e fornecer a senha quando o terminal solicitar) esperar *online* no terminal, pelo menos 10 minutos...
```
osm2pgsql version 0.96.0 (64 bit id space)

Password:
Using built-in tag processing pipeline
Using projection SRS 4326 (Latlong)
Setting up table: planet_osm_point
...
Setting up table: planet_osm_nodes
Setting up table: planet_osm_ways
Setting up table: planet_osm_rels
Reading in file: ...
Processing: Node(89942k 232.4k/s) Way(8335k 16.15k/s) Relation(1770 68.08/s) ...
```
Depois disso, se correu tudo bem, virá o anúncio *"Using 4 helper-processes"* o que significa que pode fechar o terminal que ele vai rodar em segundo plano (em *batch*). Termina com a seguinte mensagem:
```
Completed planet_osm_line
Creating indexes on planet_osm_polygon finished
All indexes on planet_osm_polygon created in 509s
Completed planet_osm_polygon
Stopped table: planet_osm_ways in 562s

Osm2pgsql took 2636s overall
```
O tempo 2636s equivale a 44 minutos.


