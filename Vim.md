### Substituir text dins en molts fitxers

En aquest exemple, es modifiquen les aparicions de la paraula _old_ per _new_ en tots els fitxers `*.txt` (i recursivament en totes les carpetes).

    find . -name *.txt -exec sed -i '' 's/old/new/g' {} \;