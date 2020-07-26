## Algoritmos Greedy
### Estrategia:
* Construye una solución paso por paso
* Un algoritmo greedy siempre toma la solución que se vea mejor en el momento. Toma decisiones optimas localmente con la esperanza de que esto llevara a una solución optima global
* Un conjunto candidato del cual se crea una solución
* Una función selectora para elegir el candidato
* Una función de factibilidad que determina si el candidato puede ser usado para contribuir con la solución
* Una función objetivo que asigna valores a una solución o solución parcial
* Una función solución que nos indicara cuando hemos descubierto una solución completa
### Características:
* En algunos casos no proveen soluciones optimas
* Puede aproximar una solución optima
* Las soluciones optimas dependen de funciones heuristicas
* Es rápido
## Algoritmos Probabilisticos
* Usan números aleatorios para decidir que hacer
* Encontrar la solución optima requiere mucho tiempo y recursos
* Incluso con el mismo input, el comportamiento del algoritmo puede variar con cada ejecución. El tiempo de corrida y el resultado pueden variar tambien
* Probabilistico vs Deterministico
  * Pueden fallar o correr infinitamente si la probabilidad de un evento es baja (Desventaja)
  * Puede mostrar diferentes soluciones para el mismo input (Ventaja)