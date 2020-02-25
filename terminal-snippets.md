Dicas para relembrar comandos que dão certo, [bash snippets](https://en.wikipedia.org/wiki/Snippet_(programming))

```sh
grep FUNCTION prepare0*.sql | grep -v COMMENT
pg_dump -s -n stable "postgres://localhost/osm_stable_br" | grep FUNCTION | grep -v ALTER | grep -v ^\-\-  | grep -v COMMENT
pg_dump -s -n stable "postgres://localhost/osm_stable_br" | grep CREATE.TABLE
```