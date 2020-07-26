# Administración de Memoria

## Endianness
Sirve para determinar como ordenar los datos de mas de un Byte en el sistema. Existen 2 tipos: Little Endian, Big Endian.

![Little and Big Endian](https://miro.medium.com/max/560/0*hNw9p6aXlcRfKqnJ.png)


### Little Endian

En el se comienza almacenando del byte menos al más significativo, siendo el ultimo byte el que tiene más peso en la secuencia.

![Little Endian](https://blindedcyclops.neocities.org/Little-Endian-cleaned.svg)

### Big Endian

En el se comienza almacenando del byte más al menos significativo, exactamente igual que como solemos representar los números (por lo menos por estos lados del mundo), siendo el primer byte el que tiene más peso en la secuencia.

![Big Endian](https://upload.wikimedia.org/wikipedia/commons/5/54/Big-Endian.svg)

## Programación Orientada a Objetos 

### Herencia 
* Los objetos hijos obtienen todo el código del padre excepto las variables privadas del padre.
* Crear una clase basada en otra existente.
* La subclase extiende una clase padre.


### Clases Abstracta
* Es una mezcla de métodos concretos y métodos no utilizados
* Declarar una clase abstracta significa que no se puede instanciar directamente, por lo tanto un objeto no puede ser creado de este tipo de clase.
* Solo se puede heredar de ella.
* Su único propósito es definir una interfaz común.


### Override
Una subclase puede sobre escribir un método de la clase padre.

### Overloading
Cuando existen distintos métodos con el mismo nombre pero con diferentes parámetros por ello se dice que estos métodos están sobrecargados.

### Polymorphism
2 Clases pueden ejecutar la misma acción de formas diferentes.
