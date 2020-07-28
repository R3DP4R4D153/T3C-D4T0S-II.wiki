## LZ78
* Desarrollado por los mismos creadores del LZ77 en 1978 (de ahí su nombre), también se le conoce como LZ2
* No usa una ventana en los datos para ser comprimidos
* Hay un diccionario que contiene las cadenas que han ocurrido previamente
* El diccionario esta inicialmente vacío y su tamaño se limita a la memoria disponible
* La palabra clave consiste de solo 2 campos, el indice o puntero que identifica la posición de un string en el diccionario y un campo que contiene el ultimo símbolo que ha sido leído de la entrada
* La representación del diccionario puede ser un árbol llamado trie
### Estrategia
* El algoritmo básico es muy simple y realiza un bucle con los siguientes pasos:
  * Mientras hayan símbolos en la entrada:
    * S = Null, Pos = 0
    * X = siguiente símbolo de entrada, S = SX
    * While S exista en el diccionario
      * Pos = Pos(S)
      * X = siguiente símbolo de entrada, S = SX
    * Output(Pos, X)
    * Salvar S en el Diccionario