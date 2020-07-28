## LZ77
* Desarrollado por Abraham Lempel y Jacob Ziv en el 77 (LZ77), También se le llama el LZ1
* El principio de este método es usar parte de la secuencia de entrada como diccionario
* El codificador mantiene un string de memoria intermediario (buffer) llamado Ventana y mueve los datos entrando a ella de derecha a izquierda conforme va codificando símbolos
* Se basa en una puerta corrediza
### Estrategia
* El algoritmo base es sencillo y realiza un loop ejecutando los siguientes pasos:
  * Encontrar la coincidencia mas larga posible de un string que inicie en el cursor y este completamente contenido en el buffer de búsqueda iniciando en el diccionario
  * El output es un triple (p,n,c):
    * p = posición de la coincidencia mas larga que inicie en el diccionario (relativo al cursor)
    * n = largo de la coincidencia mas larga
    * c = siguiente carácter en el buffer mas allá de la coincidencia mas larga
### Descompresión
* El decodificador lee cada tripleta. Dos casos pueden ocurrir
  * p es igual a cero:
    * c es escrita en el archivo de salida salida
  * p es diferente de cero
    * El substring en el buffer iniciando en la posición p (contando de derecha a izquierda) y el largo N es copiado en el archivo de salida
    * c es escrita en el archivo de salida