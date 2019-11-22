Welcome to the dicas wiki!

* [Como fazer um README.md BONITÃO](https://medium.com/@raullesteves/github-como-fazer-um-readme-md-bonit%C3%A3o-c85c8f154f8)
* [Guia básico de Markdown](https://docs.pipz.com/central-de-ajuda/learning-center/guia-basico-de-markdown#open)

* Aumento de tamanho de campo no Firebird
```
SELECT
    RDB$RELATION_FIELDS.RDB$FIELD_SOURCE,
    RDB$RELATION_FIELDS.RDB$FIELD_NAME,
    RDB$RELATION_FIELDS.RDB$RELATION_NAME,
    RDB$FIELDS.RDB$CHARACTER_LENGTH
FROM RDB$RELATION_FIELDS,RDB$FIELDS
WHERE RDB$RELATION_NAME = 'TABELA'
  AND RDB$RELATION_FIELDS.RDB$FIELD_SOURCE =  RDB$FIELDS.RDB$FIELD_NAME
```

```
ALTER TABLE TABELA ALTER CAMPO TYPE VARCHAR(25000);

```
[Tabelas de Sistemas Firebird](https://firebirdsql.org/file/documentation/reference_manuals/fblangref25-en/html/fblangref-appx04-fields.html)


* [Ajuda do GitHub](https://help.github.com/pt)
* [Ajuda do GitHub](https://help.github.com/pt)

