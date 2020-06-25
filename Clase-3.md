![Administración de Memoria](https://www.geeksforgeeks.org/wp-content/uploads/Memory-Layout-300x255.gif)

## Heap 
 * Compacta la memoria 
 * Localiza los huecos en la memoria para compactarlos
 * Es un proceso costoso

Usar el heap sí:
 * Se necesita localizar largos bloques de memoria 
 * Mantener una variable largo tiempo
 * Crear una estructura que crezca de forma dinámica

## Stack

Usar el stack sí:
 * necesita solo pequeñas variables con tipos conocidos 
 * se sabe que las variables no crecerán dinamicamente.
 * necesita que persista una variable solo en el lugar que se esta usando.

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