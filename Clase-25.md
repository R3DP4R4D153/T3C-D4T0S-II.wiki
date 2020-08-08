## Arithmetic Encoding
* Es un algoritmo usado en compresión de datos lossy y lossless
* Los símbolos frecuentemente vistos están codificados con menos bits y símbolos rara vez vistos. Tiene ciertas ventajas sobre técnicas bien conocidas como el código de huffman
### Estrategia
* Convierte el dato de entrada en un único numero float n donde (0.0 <= n < 1.0)
* El intervalo esta dividido en 2 subintervalos en el rango de probabilidad de frecuencias de ocurrencia
* Para un punto de partida y un punto final de un rango entero, el limite inferior de un elemento es el limite superior del anterior
* Por lo tanto, cada intervalo corresponde a un símbolo
* El intervalo reducido es entonces particionado recursivamente conforme se procesan mas símbolos
### Ventajas
* Flexibilidad: Puede ser usado en conjunto con cualquier modelo que provee una secuencia de probabilidades de evento
* Optimo: Es optimo en teoría y muy cercano a optimo en la practica, en sentido de codificar usando mínimo promedio de longitud de código
### Desventajas
* Lento: La forma de lograr precisión completa en código aritmetico requiere al menos una multiplicación por evento y en ciertas implementaciones hasta dos multiplicaciones y dos divisiones por evento