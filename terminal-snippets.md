Dicas para relembrar comandos que dão certo.

```sh
grep FUNCTION prepare0*.sql | grep -v COMMENT
pg_dump -s -n stable "postgres://localhost/osm_stable_br" | grep FUNCTION | grep -v ALTER | grep -v ^\-\-  | grep -v COMMENT
pg_dump -s -n stable "postgres://localhost/osm_stable_br" | grep CREATE.TABLE
```