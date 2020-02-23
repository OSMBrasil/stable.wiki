Qual a melhor prática para trocar uma versão stable no banco de dados?
Como os webservices apontam para um nome fixo, talvez não tenha problema em fazer DROP DATABASE por alguns minutos, ou durante a madrugada, a cada semestre.

```sql
-- após pg_dump osm_br_stable | gzip > /tmp/osm_br_stable-date.sql.gz
DROP DATABASE osm_br_stable;
CREATE DATABASE osm_br_stable WITH TEMPLATE osm_br_testing;
```