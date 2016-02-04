Welcome to the M-master wiki!

-La funció query($query), prepara la consulta per la base de dades.
-La funció bind($param, $value, $type=null) agafa les dades y els hi assigna el seu tipus(int, string,....)
-La funció execute($stmt) llença contra la base de dades la sentencia query preparada anteriorment.
-La funció resultset() returna el resultat de la consulta en forma d'array.
-La funció single() es el mateix que resultset peró amb només un sol resulat
-La funció rowcount() retorna el numero de fileres que s'han trobat al fer la consulta.
-La funció lastinsertid() retorna l'últim id afegit a la base de dades.
-La funció debugdumpparams() mostra els errors de la consulta realitzada.
-La resta de funcions están destinades al control de transaccions amb la base de dades.
