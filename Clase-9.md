# Software Product Quality
## Antes de empezar
* ¿Por que es este tema sobre calidad de PRODUCTOS de software?
* Calidad de software se puede referir a dos cosas diferentes}
  * Calidad en el PROCESO de crear software
  * Calidad en el PRODUCTO de software
* Antes de comenzar
  * ¿Que es QA?
  * ¿Que es QC?
  * ¿Que es testing?
* Muchas veces estos términos se usan intercambiándolos
  * Pero no son lo mismo
* QA es QUALITY ASSURANCE
* Quality Assurance es un conjunto de actividades diseñadas para asegurar que el proceso de desarrollo o mantenimiento sea adecuado para asegurar que un sistema cumplirá sus objetivos
* QC es QUALITY CONTROL
* Quality Control es un conjunto de habilidades diseñadas para evaluar un producto de trabajo desarrollado
* Testing es una de las actividades de Quality Control. Es el proceso de ejecutar un sistema con la intencion de encontrar defectos
* Vera muchas descripciones de trabajo marcadas como QA cuando en realidad el rol es solo de testing
* Muchos declaran ser "Ingenieros en QA" cuando deberían decir que son "Testers"
* "Ingeniero en QA" suena mejor que "Tester"
* QA y QC son esenciales para lograr calidad de software
* Aplicar solo QA puede optimizar los procesos para crear software de calidad. Pero nunca se sabrá si el producto tiene la calidad deseada
* Igualmente QC es únicamente aplicar tests sin tener visión sobre como evitar defectos durante el proceso
* Así que recuerde:
  * QA es el proceso de organizar para obtener calidad
  * QC es usado para verificar la calidad del producto final
  * Testing es una de las muchas técnicas involucradas en QC
## ¿Que es calidad?
* ISO define calidad como el grado en que un conjunto de características cumplen con requisitos
  * Requisitos funcionales
  * Requisitos no funcionales
* Hay muchas especificaciones/estándares relacionadas con calidad de software
## ISO/IEC 9126-1 Calidad de Software
* Estándar de calidad de Software generalmente aceptado
* El objetivo fundamental es hablar sobre algunos de los prejuicios humanos mas conocidos que podrían afectar de forma negativa la entrega y percepción y entrega de un proyecto de desarrollo de software
* Se divide en 4 partes:
  * Modelo de calidad
  * Métrica interna
  * Métrica externa
  * Calidad en el uso de métrica
* Se enfoca en el producto, no en el proceso
  * Pero no significa que no sea importante para QA
* El modelo de calidad define los atributos de calidad internos y externos
* Interno esta relacionado con estructura de software, arquitectura, código: Atributos estáticos
* El externo se relaciona a como el código se comporta bajo ciertas circunstancias
## La verdad acerca del Software
* La mayoría del tiempo un nuevo sistema es:
  * Fácil de controlar
  * Tiene un diseño limpio y bonito
  * La mayoría de las personas involucrada tiene conocimiento pleno del código, componentes y el sistema entero
  * Los defectos se resuelven rápido
  * Nadie le teme al sistema
* A como el tiempo avanza
  * Muchos arreglos en caliente
  * Correr para llegar a fechas poco realistas
  * Los programadores comienzan a hacer código para terminar el código lo mas pronto posible
  * El software comienza a degradarse
* Las cosas cambian
  * Alta complejidad
  * Baja capacidad de mantenimiento
  * Los cambios son caros, con mucho riesgo y lentos
  * El sistema es un misterio para los programadores
  * Nadie lo quiere tocar, solo unos cuantos valientes
* ¿Que podemos hacer para evitar que el software se convierta en un monstruo terrorífico?
* El software es un ser viviente. Que no se le olvide
* Apuntar a la capacidad de mantenimiento ya que es un buen escudo contra el software malvado (no hablamos de virus)
* Se "pudre" con facilidad
* Evitar que se pudra es difícil, pero crear software menos propenso a pudrirse no lo es
## Testing
* Es el proceso de ejecutar un programa con la intención de encontrar errores
* A veces, Testing es la ultima parte de un proceso de desarrollo largo y a veces, el tiempo para hacer Testing se usa para finalizar el código
* Las personas suelen evitar el Testing creyendo que es un proceso muy caro en tiempo y dinero
* Si no se prueba el código, se están dejando errores potenciales que serán incluso mas caros
* La mentalidad debe ser: Invierta tiempo y dinero ahora en lugar de invertir aun mas después
* Diseñadores flojos para hacer pruebas pueden encontrar de gran ayuda seguir un diseño orientado a pruebas
* Dos tipos de Testing:
  * Caja negra
  * Caja blanca
* Dentro de las categorías de caja negra/blanca hay muchos tipos de pruebas:
  * Instalación
  * Compatibilidad
  * Regresión
  * Aceptación
  * Alpha
  * Beta
  * Funcional
  * Accesibilidad
  * Seguridad
* Tambien hay diferentes niveles en los que la prueba es aplicada
  * Testing de unidad
  * Testing de integracion
  * Testing de componentes de interfaz
  * Testing de sistema
* Algunas veces la linea entre estas definiciones se vuelve borrosa
### Testing de caja negra
* Vea el programa como una caja negra, no se sabe lo que hay dentro
* Su objetivo es estar completamente desinteresado en el comportamiento interno y estructura del programa
* Concéntrese en encontrar circunstancias en las cuales el programa no se comporta de acuerdo a especificaciones
* Si no se que hay dentro ¿Como lo debo probar?
* Los datos de prueba están basados en la especificación del programa
* Para encontrar errores en el programa, el criterio es un testing exhaustivo de entradas
  * Hacer uso de cada entrada posible
  * Esto es casi imposible
  * Concéntrese en maximizar el numero de errores encontrados en un set de clases finitos
### Testing de caja blanca
* También conocido como testing basado en lógica
* Permite examinar la estructura interna del programa
* Obtiene los datos de prueba mediante un examen de la lógica y estructura del programa
* Se enfoca en ejecutar la mayoría (Si no es que todo) el código al menos una vez
* Prueba todos los posibles caminos para controlar el flujo del programa

### Testing de unidad
* El testing de unidad es todo acerca de caja blanca. Esta enfocado en probar un modulo del software
* No es un concepto nuevo, ha estado presente desde los setentas
* Es una técnica probada que mejora la calidad del código mientras se ganan mas conocimientos de los requisitos funcionales
* Una prueba de unidad es:
  * Una pieza de código (Usualmente un método) que invoca otra pieza y comprueba que tan correctas son algunas asunciones luego
  * Si las asunciones son falsas, la prueba de unidad fallo
  * Una "Unidad" es un método o función
* Una buena prueba de unidad debería ser:
  * Automatizada y repetible
  * Fácil de implementar
  * Una vez escrita, debería permanecer para uso futuro
  * Cualquiera debería ser capaz de correrla
  * Debe correr al presionar un botón
  * Debe correr rápidamente
* Hay una mejor forma de codificar pruebas de unidad
* xUnit es una colección de frameworks de pruebas de unidad que deriva del SUnit de Smalltalk
* Para C++ hay muchos frameworks de xUnit, Por ahora se usara CppUnit

## De vuelta a capacidad de Mantenimiento
* Antes se hablo como el software se pudre y sobre lo fácil que puede pasar sin que se note
* Sin embargo hay algunos "olores" que pueden hacerle saber que el software comienza a podrirse
### "Olores" de diseño
* Rigidez: Tendencia del software a ser difícil de cambiar, incluso en maneras simples
* Fragilidad: Tendencia del programa a romperse en muchos lugares cuando un solo cambio es hecho
* Inmovilidad: Partes del sistema podrían ser re usados, pero es muy difícil y hay riesgo al separar dichas partes
* Viscosidad: Hacer lo correcto es mas difícil que hacer las cosas mal. Se siente mas como hackear que escribir código
* Complejidad innecesaria: Contiene elementos que no son útiles en el momento. Muchas partes bonitas que nadie usa
* Repetición innecesaria: Muchas estructuras repetidas que podrían estar en un solo lugar
* Opacidad: El código es difícil de interpretar y no expresa la intención real
### ¿Como evitar los olores de diseño?
* Hay ciertos principios de diseño que sienta las bases para prolongar la vida del software sin que se pudra