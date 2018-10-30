
Passo a passo para fazer carga ou manutenção do *stable*.

## Base de dados
```sh
# after wget to /root/sandbox/brazil-latest.osm.pbf
# after copy/paste this script replacing the myPassword to the real password

psql postgres://postgres:myPassword@localhost -c "CREATE DATABASE osm_stable_br;"

git clone https://github.com/OSMBrasil/stable.git
cd stable

psql postgres://postgres:myPassword@localhost  osm_stable_br  \
     -c "CREATE EXTENSION IF NOT EXISTS hstore; CREATE EXTENSION IF NOT EXISTS postgis;"

osm2pgsql -E 4326 -c -d osm_stable_br -U postgres -W -H localhost --slim --hstore \
   --extra-attributes --hstore-add-index --multi-geometry --number-processes 4 \
   --style /usr/local/share/osm2pgsql/empty.style \
   /root/sandbox/brazil-latest.osm.pbf
```
