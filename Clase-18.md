# Heuristic Algorithms
* Los algoritmos que encuentran soluciones son cerrados y óptimos
* Escenarios en los que la precisión se sacrifica por desempeño
* También llamados algoritmos de aproximación
* Ejemplos incluyen:
  * Algoritmos genéticos
  * Algoritmos greedy
## Algoritmos Genéticos
* En los 50s y 60s científicos estudiaron el sistema evolutivo con la idea de usarlo como herramienta para optimizar problemas de ingeniería
* Inspirados por el proceso de evolución biológica y basados en los conceptos de mutación, selección natural y herencia de genes
* Los algoritmos genéticos son algoritmos de búsqueda adaptativos heuristicos basados en ideas evolucionarias de selección natural y genética
* Representa la explotación inteligente de una búsqueda aleatoria para resolver problemas de optimizacion
* No es completamente aleatorio. Explotan información historica para dirigir la búsqueda
* Esto estimula el proceso de selección natural. Usa técnicas basadas en la biología evolutiva tales como herencia, mutación, selección y recombinación
### Definiciones
* Célula: Contiene cromosomas
* Cromosomas: Conjunto de genes. Esquema o plano de un individuo
* Genotipo: Colección de genes responsables de un rasgo en particular
* Rasgo: Aspecto del individuo
* Reproducción: Combinación de genes parentales
* Mutación: Errores en la reproducción
* Individuo: Toda posible solución
* Fitness: Función usada para seleccionar los mejores individuos. Cuantas veces puede reproducirse antes de morir
* Población: Grupo de individuos
* Espacio de búsqueda: Todas las soluciones posibles para un problema
* Genoma: Colección de cromosomas para un individuo
### Representación de la solución
* La representación típica es un array de bits
* Intente usar una representación de largo fijo. Esto facilitara el crossover
* Inicialmente se dio una solución al problema de knapsack usando programación dinámica. ¿Que pasaría si se usan algoritmos genéticos?