Si només volem obtenir facetes o agregacions, i no els documents resultants d'una query, cal posar:

```javascript
"query": {
  (..)
},
"size": 0
```

[Fer més ràpides les agregacions](http://www.elasticsearch.org/blog/disk-based-field-data-a-k-a-doc-values/)

Retornar els resultats amb count=0 en agregacions:

```javascript
"terms": {
  "field": "subsample_type",
  "min_doc_count": 0
}
```