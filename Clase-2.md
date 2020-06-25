# Administración de memoria

## Jerarquía de memoria:

![](https://allanlopezunah.files.wordpress.com/2016/09/jerarquia.png)

## Esquemas de administración de memoria

* Programas de longitud variable
* Liberación de espacio en memoria 

## Memoria virtual

Cada programa tiene un espacio en memoria el cual esta separado en paginas o arreglo de espacio.

## Stack

* Es una sección del memory layout. Se comporta en LIFO ("Last In - First Out").
* Esta compuesto en un set de Stack Frame, cada Frame es una llamada de función.
* Cuando una función es llamada un nuevo Stack Frame es insertado en el Stack.
* Cuando una función retorna, un Stack Frame se remueve.

Cada Stack Frame contiene al menos los siguientes elementos:

* Espacio de Almacenamiento para cada variable automática para cada nueva función llamada
* Numero de linea de la función llamada (Donde retornar)
* Argumentos o parámetros de la función llamada.

Otras caracteristicas:
* El Stack administra la memoria.
* Cuando un Stack Frame sale del Stack, todo el almacenamiento es eliminado automáticamente.
* Existe conocimiento del limite del tamaño de la variable.

## Heap

* Es una sección de process memory layout
* No es administrado de forma automática, asi que hay que ser cuidadoso al tratar con el Heap
* El programador tiene que interactuar directamente con el Heap
  * Asignar memoria
  * Des-asignar/liberar memoria
  * Re-dimensionar memoria

Como interactuar con el heap:
* malloc 
* calloc
* realloc
* free

### Malloc 
* Asigna un solo bloque de memoria
* No libera ni inicia la memoria 
* Velocidad rápida

### Calloc
* Asigna múltiples bloques de memoria
* La memoria se inicia en 0 usando `calloc()`
* Velocidad lenta

Si se evita usar el heap:
* Se puede hacer
* El programador se ve muy restringido con lo que puede hacer 
* No se podrían hacer estructuras de datos