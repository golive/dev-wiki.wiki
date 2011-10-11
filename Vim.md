### Substituir text en múltiples fitxers
Extret de la documentació de `argdo`

    :args *.[ch]
    :argdo %s/\<my_foo\>/My_Foo/ge | update

This changes the word "my_foo" to "My_Foo" in all *.c and *.h files.  The "e"
flag is used for the ":substitute" command to avoid an error for files where
"my_foo" isn't used.  ":update" writes the file only if changes were made.

Si dóna l'error `E21: Cannot make changes, 'modifiable' is off`, cal fer abans:

    :set modifiable

***

### Combinacions de tecles interessants

[i] `<CRL-P>`: enganxa la última paraula escrita (sense símbols de puntuació)