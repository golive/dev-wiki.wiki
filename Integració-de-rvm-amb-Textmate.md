Per defecte Textmate agafarà el ruby definit com a *default* en el rvm (o el de sistema).  
Per tal de definir un ruby específic per projecte, i fins i tot per branca de git, cal crear un
*wrapper* en la carpeta arrel del projecte de Textmate.

Suposem que per al projecte actual treballem amb el ruby `1.9.2@rails3`, per crear el *wrapper* fem el següent:

    $ rvm wrapper 1.9.2@rails3 textmate [binaries list]

Aquesta comanda ens crearà uns fitxers a `~/.rvm/bin` amb el prefix `textmate_` i si no hem especificat una llista de binaris, aquests seran per defecte ruby, gem, rake, irb, rdoc, ri, and testrb. Per al binari ruby, el fitxer generat serà:

    #!/usr/bin/env sh
    if [ -s "/Users/Gerbert/.rvm/environments/ruby-1.9.2-p0@rails3" ] ; then
      . "/Users/Gerbert/.rvm/environments/ruby-1.9.2-p0@rails3"
      exec ruby "$@"
    else
      echo "ERROR: Missing RVM environment file: '/Users/Gerbert/.rvm/environments/ruby-1.9.2-p0@rails3'"
      exit 1
    fi

Ens podria interessar definir millor la llista de binaris perquè no crei tants *wrappers*, o afegir-ne més, per exemple rspec o bundle.

Si volguéssim definir aquest ruby com a binari per defecte en tot el Textmate, hauríem de definir una variable d'entorn (*Preferences... > Advanced > Shell Variables*) anomenada `TM_RUBY` amb el valor `/Users/Gerbert/.rvm/bin/textmate_ruby`.

En canvi, si volem un ruby específic per al projecte actual, copiem el *wrapper* a la carpeta del projecte i definim la variable d'entorn de projecte `TM_RUBY` amb la ruta absoluta al fitxer copiat. Podem versionar aquest fitxer de manera que serà específic de la branca actual. Textmate no necessita reiniciar-se per agafar la nova configuració, igualment en cas de canvi de branca.

Amb això ja podrem executar codi ruby [control-R]. Si a més definim la resta de variables per a els altres binaris (per a rubygems, `TM_GEM`), ja podrem fer servir els bundles que requereixen gem, rake, rspec, etc...