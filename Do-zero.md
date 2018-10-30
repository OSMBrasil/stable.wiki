
Passo a passo para fazer carga ou manutenção do *stable*.

## Base de dados
```sh
psql postgres://postgres:myPassword@localhost -c "CREATE DATABASE osm_stable_br;"
git clone https://github.com/OSMBrasil/stable.git
cd stable
psql postgres://postgres:myPassword@localhost  osm_stable_br < src/lib.sql
```
