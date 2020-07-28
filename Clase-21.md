# Compresión de Archivos
* Reducción de Bit-Rate implica codificar información usando menos bits que la presentación original
* Tipos de compresión:
  * Lossless compression: Reduce bits identificando y eliminando redundancia estadística, no se pierde información
  * Lossy compression: Reduce bits identificando y eliminando información innecesaria
  * Codificación aritmética: Usa algoritmos lossy y lossless. Los símbolos vistos con frecuencia son codificados con menos bits que los símbolos vistos rara vez. Codifica todo el mensaje en un solo numero
## Algoritmos Lossy
### Lossy Compression
* Compresión en la cual alguna información del mensaje original se pierde
* Esto significa que la secuencia original no puede ser regenerada del mensaje comprimido
* Es la clase de método de codificación de datos que usa aproximaciones inexactas para representar contenido
* Tecnología de lossy compression bien diseñada logra reducir significativamente el tamaño de archivos antes de que se note ninguna degradación
* La Lossy Compression es mayormente usada para comprimir multimedia, especialmente en aplicaciones de media streaming
### Lossless compression
* Reduce bits identificando y eliminando redundancia estadística
* No se pierde información. Estos algoritmos permiten comprimir los datos perfectamente
* Ejemplos de Algoritmos de Lossless compression
  * Código de huffman
  * LZ77
  * LZ78
  * LZW
## Algoritmo de Huffman
* Desarrollado por David Huffman en el MIT en 1950
* La idea es asignar códigos binarios lo mas corto posible a aquellos símbolos que presentan la mayor frecuencia en la data
* Símbolos poco frecuentes tendrán códigos mas largos
* El algoritmo construye un árbol binario usado para asignar código binario a cada símbolo de entrada
### Estrategia:
* Primero se deben obtener los datos estadísticos de cada símbolo
* Se ordenan los símbolos de acuerdo a su probabilidad. Estos datos ordenados representan el nodo inicial para la construcción del árbol. Si solo hay un nodo en la lista, se termina
* Seleccione los 2 nodos (Izquierda y Derecha) de la lista con menor posibilidad
* Un nuevo nodo (F) es creado y se construye un subarbol siendo F el árbol e I y D los hijos izquierdo y derecho respectivamente. El arco entre el nodo F y L se marca como 0 y el arco entre F y D como 1
* F es agregado a la lista enlazada, con la probabilidad siendo la suma de los I y D
### Descompresión
* El descompresor lee el primer bit de los datos comprimidos, si es cero se mueve a la Derecha, si es 1 hacia la izquierda
* El proceso es repetido para el siguiente bit
* Cuando el descompresor alcanza una hoja, encuentra el código original y retorna el valor del símbolo como datos descomprimidos
* El descompresor se pone de nuevo en la raíz del árbol y el proceso es repetido de nuevo