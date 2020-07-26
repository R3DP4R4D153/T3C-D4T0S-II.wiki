# Algoritmos de ordenamiento
## Búsqueda Secuencial
* El algoritmo de búsqueda mas simple
* Usado para buscar un elemento en un vector
* Tiene una complejidad O(n)
## Binary search
* Encuentra un numero en un array ordenado
* Compara la entrada con el elemento en el medio
* Si la entrada coincide, retorna el indice a ese elemento
* De otra manera, corre el algoritmo con el subarray izquierdo o derecho, dependiendo de si el elemento de entrada es mas grande o pequeño que el elemento del medio
* El array debe ser ordenado
* Complejidad O(log(N))
## Interpolation Search
* Modificación de la búsqueda binaria
* En cada paso se intenta calcular donde podría estar el elemento
* Basado en la idea de buscar a alguien en sus contactos dependiendo de su letra
* Complejidad O(N)
## Hashing
* Mapea conjuntos grandes de datos en pequeños conjuntos
* Es un método de búsqueda rápido
* La función Hash permite encontrar y asignar un indice a un valor llave
* Puede mapear varias llaves (keys) al mismo indice
* Cada espacio de la tabla hash tiene asignado un conjunto de datos
* Cada espacio se llama cubeta
* Transforma llaves en indices
* La función básica de hash para números es la función de identidad. No es usada
* La función ideal es biyectiva o inyectiva. Estas funciones no son usadas
### Funciones hash: Aritmética modular
* Use un numero primo
* El indice es el residuo de dividir la llave entre un numero (modulo)
* El numero define la cantidad de cubetas en la tabla hash
### Funciones hash: Método de medio cuadrado
* Eleva la llave al cuadrado
* Toma los elementos r del medio del resultado
* Le da un valor entre 0 y (2**r) - 1
### Funciones hash: Método de truncado
* Ignora parte de la llave y usa el resto como el indice del array
* No se necesitan números sucesivos
### Funciones hash: Método de Folding (Doblado)
* Divide la llave en partes
* Combina estas partes (Tal vez usando los operadores / * + -)
* Por ejemplo, divida un numero de 8 dígitos en grupos de 3 dígitos y sume estos grupos
## ¿Cual es el problema de las tablas hash?
### Colisiones
* Las colisiones son prácticamente inevitables
* Dos o mas llaves con el mismo indice
* Elección de función hash incorrecta
* Casi todos los espacios hash restantes están vacíos mientras que algunos están llenos y presentan colisiones
* Pequeñas tablas hash y muchas llaves para ser buscadas
* Manejo de colisiones en algunos casos es muy costoso
## ¿Como manejar colisiones?
### Pathfinding
* Encuentra la ruta mas mas corta entre 2 puntos
* Usado para resolver laberintos
* Basado en el algoritmo Dijkstra
* Se puede abstraer su funcionalidad diciendo que es un algoritmo que explora sus nodos adyacentes y elige el mas cercano
* Es usualmente implementado como un algoritmo que corre sobre una matriz
* Cada celda de la matriz es un nodo
* Estos tipos de algoritmos son usados en juegos de estrategia
### Random Bouncing
* Forma mas simple con obstáculos
* No debería ser usada
* El algoritmo tendrá un comportamiento "Estúpido"
* El algoritmo intenta llegar directamente a la meta, si encuentra un obstáculo ira hacia una celda adyacente e intentara de nuevo
* Usualmente este algoritmo no encuentra el camino
### Object Tracing
* Si se sigue el muro de la izquierda o la derecha se encontrara el camino eventualmente
* Básicamente, debe ir directo a la meta y, si se encuentra un obstáculo, seleccione una pared y rodee el obstáculo hasta encontrar una forma de llegar directamente a la meta
### Búsqueda en amplitud
* Basado en búsqueda en grafos
* El problema tiene una celda inicial y una celda meta. Desde la celda inicial, visite cada celda a un brinco de distancia
* Si no se encuentra la meta, visite las celdas a dos brincos, si no, a tres brincos, y continué. Deténgase cuando encuentre la meta
* Si hay un camino a la meta, este algoritmo lo encuentra
* Es ineficiente
* Movimientos diagonales vs movimientos verticales y horizontales (Mejores los diagonales)
* Paso 1: Añada la celda inicial a una cola
* Paso 2: Marque la celda inicial como visitada
* Paso 3: Saque la celda de la cola
* Paso 4: Si la celda es la meta, el algoritmo termina
* Paso 5: Si todas las celdas adyacentes fueron visitadas, marque el puntero previo como la celda actual y añada los a la cola
* Paso 6: Vaya al paso 3 hasta que se complete la cola
### Búsqueda por distancia
* Búsqueda por amplitud asume la misma distancia entre vertical, horizontal y diagonal
* Esto significa que es un recorrido cuadrado
### El mejor pathfinding heuristico
* Basado en la distancia mas corta al objetivo
* El algoritmo hará una mejor decisión, procesara menos celdas, le tomara menos tiempo hacer los cálculos, y se obtendrá una ruta mas corta
* Este algoritmo tal vez no encuentre la ruta mas optima