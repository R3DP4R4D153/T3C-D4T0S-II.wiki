### Include
* Incluye pasos de un caso de uso a otro quedamos en la diapositiva de colab.
### Extends
* Permite modificar el comportamiento de la base del caso de uso
### Generalización
* Permite reemplazar el comportamiento de la base del caso de uso
* Es una relación más teórica
* Puede ser difícil de entender
* Por ahora mantenga el include y el extend en mente
## Diagramas de Clase
* También conocido como vista estática
* Captura la estructura de un objeto. Incluye todas las estructuras y operaciones del programa
* No contiene información relacionada con el comportamiento dinámico
* Los tipos de relación son:
  * Asociación: Describe la Conexión entre las instancias de 2 clases
  * Dependencia: Relación entre 2 elementos modelo
  * Generalización: Usado para representar herencia, Es una relación entre una descripción general y una específica
  * Realización: Relación entre especificación e implementación
  * Uso: Situación en la cual un elemento necesita de otro
### Agregar y Componer ¿Cual es la diferencia?
* Depende si el objeto encerrado es solitario o no
  * Si el objeto esta solo, es un agregado
  * Si el objeto depende del contenedor, es un compuesto
## Modelo Dinámico
### Diagrama de secuencia
* Usado para formalizar el comportamiento dinámico del sistema y visualizar la comunicación entre objetos.
### Como ingenieros:
* Evite quedarse en el lado empírico
* Modele el problema antes de programar
* Piense
* Sea formal
# Patrones de diseño
## ¿Que es un patrón?
* Regularidad discernible
* Una cosa que un diseñador experto sabe que no tiene que hacer es resolver cada problema desde primeros principios
  * ¿Por que?
  * ¿Tiene sentido?
  * No reinvente la rueda
* Los diseñadores expertos re usan soluciones que funcionaron en el pasado
* Basados en experiencia para crear nuevos diseños
* Es una solución reusable a un problema recurrente en cierto contexto
* Contiene una descripción de objetos que se comunican y clases personalizadas para resolver un problema general en un contexto particular
* Un patrón puede ser pensado como buena práctica, una solución probada a un problema
* Patrones de diseño son conocidos pro profesionales del software alrededor del mundo
* Tiene ciertos elementos
  * Nombre: Describe el patrón
  * Problema: Describe donde aplicarlo
  * Solución: Describe los elementos de su diseño
  * Consecuencias: Describe resultados