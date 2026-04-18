# SPARQL

SPARQL事例をまとめておきます。

## 学習指導要領の一覧を出す

告示時期URI、告示時期の開始日、学習指導要領URI、学習指導要領リソースのラベル（日本語）を取り出す。

```ttl
SELECT *
WHERE {
  ?s a <https://w3id.org/jp-cos/CourseOfStudy> .
  ?s <https://w3id.org/jp-cos/issuedPeriod> ?jiki .
  ?jiki <http://schema.org/startDate> ?jikidate .
  ?s <http://schema.org/name> ?name .
  FILTER(lang(?name) = "ja")
}
```