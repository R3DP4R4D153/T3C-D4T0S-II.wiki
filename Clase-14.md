# Análisis de algoritmos
## ¿Qué es diseño?
* Un plan o dibujo producido para mostrar la apariencia y funciones de un objeto antes de que se construya
* Es el propósito, plan o intención que existe tras una acción, hecho u objeto material
## Proceso de diseño de algoritmos
* Formular el problema con la suficiente precisión matemática. Pregunte concreta-mente y comience a pensar en el algoritmo solucionando el problema
* Diseñar un algoritmo para algún problema
* Analizar el algoritmo para saber si es correcto y evaluar si es eficiente
## Técnicas de diseño de algoritmos
* Son útiles para tratar la complejidad inherente de un problema y formular un algoritmo para solucionarlo
* Hacerse familiar con estas técnicas es un proceso gradual
* Con experiencia es sencillo asociar problemas con categorías
## Categorías de técnicas
* Dividir y vencer
* Backtracking
* Programación dinámica
* Algoritmos heuristicos
  * Genetic algorithms
  * Greedy Algorithms
* Algoritmos probabilisticos
## Divide y vencerás
### Estrategias
* Divide: Rompa el problema en varias partes
* Vence: Resuelva el problema por partes recursivamente
* Combine las soluciones de subproblemas en una solución mayor
### Características
* Una vez que el problema se vuelve tan pequeño que no tenemos que recursar, estamos en el caso base
* Subproblemas independientes
* Recursivo
* Muy eficiente
* Puede ser paralelizado naturalmente
### Ejemplos
* QuickSort
* Algoritmo de Strassen
* Algoritmo de Karatsuba
## Backtracking
### Estrategia
* Es una forma metódica de intentar varias secuencias de decisiones, hasta que se encuentra una que funciona
* Puede ver las soluciones posibles como un árbol
* El problema de espacio consiste en estados (nodos) y acciones (caminos). Cuando un nodo solo puede ver caminos a nodos conectados
* Si un nodo solo lleva al fracaso, se regresa y se intenta por otro camino. Repetir hasta alcanzar el éxito
### Características
* Se intentan eliminar todas las posibilidades sistemáticamente
* Encuentra todas o algunas soluciones
* Usado extensivamente por lenguajes como el prolog
* Un backtracking natural es un algoritmo recursivo
### Ejemplos
* "El problema del tour del rey"
* Laberintos
* Problemas de colorear grafos
## Programación Dinámica
### Estrategia
* Divide: Rompa el problema en varias partes
* Vence: Resuelva el problema por partes recursivamente
* Combine las soluciones de subproblemas en una solución mayor
### Características
* Estructura óptima: La solución a un problema de optimización combinando soluciones óptimas con sus subproblemas
* Sobreponer subproblemas: El espacio para subproblemas debe ser pequeño, se debe solucionar el mismo subproblema una y otra vez