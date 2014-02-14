Si només volem obtenir facetes o agregacions, i no els documents resultants d'una query, cal posar:

```javascript
"query": {
  (..)
},
"size": 0
```