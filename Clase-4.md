## Puntero

### Que es un puntero?

Un puntero almacena una referencia a otro valor, Este almacena la dirección en memoria .

* Para asignar un valor a un puntero se necesita usar el operador &
* Para obtener un valor puntuado por un puntero se usa el operador *

Un puntero en C es un tipo especial de dato:
 * int* 
 * double* 
 * char*
 * struct*
 * void*

### Arrays y aritméticos
* Declarar un array usando por ejemplo "int vec[s]" es alocar un bloque continuo de memoria.
* La variable "vec" es un puntero al primer elemento de la variable.
### Referencia
* El termino referencia significa casi lo mismo que el término "Puntero".
* Algunas veces los punteros son más usados en un contexto de C/C++.
* Es usado más en el contexto de pasar parámetros.
* Pasándola por valor significa:
  * Quien llama no ve los cambios hechos por quien es llamado.
  * El llamado recibirá una copia independiente.
* Pasándola por referencia significa:
* Los cambios se notan en ambos lugares


## Sharing
### ¿Que es Sharing?
Tener más de un puntero apuntando al mismo lugar.

## Copy Constructor
### Constructor: 
Usado para inicializar un objeto creado.
### Copy Constructor: 
Usado para inicializar un objeto creado desde otro objeto.