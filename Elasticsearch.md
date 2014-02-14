Si només volem obtenir facetes o agregacions, i no els documents resultants d'una query, cal posar:

```javascript
"query": {
  (..)
},
"size": 0
```

[Fer més ràpides les agregacions](http://www.elasticsearch.org/blog/disk-based-field-data-a-k-a-doc-values/)