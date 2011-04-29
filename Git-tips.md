**Make an existing git branch to track a remote branch?**
```
git branch --set-upstream foo upstream/foo
```
***

**Recuperar un fitxer esborrat**

Sabent la ruta del fitxer que volem recuperar, obtenim el commit on es va esborrar el fitxer:
```
git rev-list -n 1 HEAD -- <file_path>
```

Recuperem el fitxer
```
git checkout <deleting_commit>^ -- <file_path>
```

En una sola comanda, si `$file=<file_path>`:
```
git checkout $(git rev-list -n 1 HEAD -- "$file")^ -- "$file"
```