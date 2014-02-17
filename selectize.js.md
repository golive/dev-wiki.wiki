Fer que quan el camp de cerca estigui buit, descartar les options en cache

```javascript
    onSearchChange: function(value) {
      var self = this;
      var fn = self.settings.load;
      if(value == "") {
        self.clearOptions();
        self.refreshOptions();
      }
      if (!fn) return;
      if (self.loadedSearches.hasOwnProperty(value)) return;
      self.loadedSearches[value] = true;
      self.load(function(callback) {
        fn.apply(self, [value, callback]);
      });
    },
```