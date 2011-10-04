Si en el servidor de producció no es vol que es carreguin els `.rvmrc` dels projectes perquè el procés rails no vulgui carregar un ruby o un gemset que no existeix, cal posar la següent línia en els fitxers de configuració `/etc/rvmrc` o a `~/.rvmrc`

    rvm_project_rvmrc=0