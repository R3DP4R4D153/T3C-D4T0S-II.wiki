# External Storage Structure
* Los dispositivos de almacenamiento en computadores son tipicamente clasificados en primario (o memoria principal) y secundario (o memoria periférica)
* Almacenamiento primario usualmente se refiere a RAM
* Secundario se refiere a discos duros, SDD, USB, etc ¿Cuales es la diferencia entre el almacenamiento primario y secundario?
## Hard Disk Drive
* Conocido como disco duro, abreviado como HDD
* No es volátil
* Guarda los datos en platos rígidos de superficie magnética que rotan rápidamente
* Es una superficie sellada que contiene un numero de platos en fila
* Cabezas de búsqueda/escritura son posicionados encima de cada plato
* Los discos duros son referidos como dispositivos de almacenamiento de acceso directo
* Lo que significa que le toma el mismo tiempo accesar cualquier grabado en un archivo
* Comparece con una cinta
### Los platos
* Los platos son discos circulares metálicos montados dentro de un disco duro
* Están montados en una pila, acoplados a un motor para crear mas espacio
* Hechos de aluminio o extractos de vidrio
* Cubiertos en una capa de oxido férrico o aleación de cobalto
### Pistas
* Cada plato esta dividido en miles de círculos concentricos
* Estas pistas se parecen a los anillos anuales de un árbol
* Toda la información es guardada en las pistas
* La pista exterior es la cero
* Cada pista puede guardar grandes cantidades de datos, contados en hasta miles de bytes
* Hay pistas en ambos lados del plato
### Sectores
* Cada pista esta dividida en pequeñas unidades llamadas sectores
* Es la unidad básica de almacenamiento de datos en un HDD
* Una pista esta dividida en miles de sectores, cada sector puede almacenar mas de 512 bytes
* Algunos bytes adicionales son necesarios para mantener las estructuras de control y la detección y corrección de errores
* Los sectores son agrupados en clusters
* La lineas de intersección permiten detectar el inicio y fin del sector
### Cabezales de lectura/escritura
* Interface entre el campo magnético donde los datos son almacenados y los componentes electrónicos del disco duro
* Convierte los bits en pulsos magnéticos cuando debe ser guardado en el plato
* Realiza el proceso inverso a leer información del disco
### Método del cilindro
* Si el plato tiene 200 pistas en cada lado, el disco tiene 200 cilindros
* Cada plato tiene 2 lados
* Si el disco tiene 11 platos. las superficies se nombran del 0 al 19
### Método del sector
* Cada pista esta dividida en sectores cada sector tiene un espacio de almacenamiento fijo
* La dirección del registro es la del sector
## Tiempo de Acceso al Disco
### Para un cabezal móvil
* Se calcula como:
  * Tiempo de acceso = Tiempo de posicionamiento + Tiempo de activación de cabezal + Delay Rotacional + Tiempo de transferencia
### Para una cabeza en movimiento
* Hay una cabeza por pila
* Se calcula como:
  * Tiempo de acceso = Tiempo de activación + Delay Rotacional (Seleccion de sector) + Tiempo de transferencia
### Tipos
* IDE, o Integrated Drive Electronics. Se usaba este termino para diferenciar una nueva tecnología de discos duros
* Las especificaciones incluían interfaz ATA. Que significa Advanced Technology Attatchment
Cuando el Serial ATA (SATA) fue introducido, el viejo termino ATA fue cambiado por PATA (parallel ATA)
* El termino IDE es ahora obsoleto
* SCSI(Small Computer System Interface) es un set estandar para conectar una computadora a algún dispositivo
* La versión actual de SCSI es SAS(Serial Attached SCSI) la cual es una versión serial del SCIS y sigue en uso
## Disk Array
* Data Striping:
  * Técnica para dividir lógicamente data secuencial
* Mirroring
  * Replicacion de volúmenes lógicos de disco en separación de HDD físico en tiempo real para asegurar la viabilidad continua
### Bit de pariedad/Check
* Bit de pariedad par: 1 si el numero de unos en los bits de un string dado es impar
* Bit de pariedad impar: 1 si el numero de unos es par
## RAID 0
* Arreglo redundante de discos poco costosos
* Striping de nivel de bloqueo
* No hay pariedad
* No hay mirroring
* No hay redundancia
* Mejora de rendimiento
* Espacio adicional
* Sin tolerancia de fallos
* Si un disco falla, todo el arreglo es destruido
* Acceso paralelo
* Mínimo 2 discos
## RAID 1
* Mirroring
* No hay pariedad
* No hay striping
* Los datos están escritos idénticamente en 2 dispositivos
* Al menos 2 discos
* Redundancia
## RAID 2
* No son comúnmente usados en practica
* Existe la implementacion
* Striping a nivel de bits
* Todas las rotaciones de los discos son sincronizados
* El bit de pariedad es calculado a través de un set de bits correspondiente y guardado en al menos un dispositivo de pariedad
## RAID 3
* Striping a nivel de bits
* Pariedad dedicada
* Todas las rotaciones de discos están sincronizadas
* La pariedad se calcula a través de un set de bytes correspondiente y almacenado en un dispositivo de pariedad dedicado
* No se usa en practica comúnmente
* Existe la implementación
## RAID 4
* Striping a nivel de bloqueo
* Pariedad dedicada
* Equivalente a RAID 5 con la diferencia que la pariedad esta guardada en un solo dispositivo
* Los archivos están distribuidos entre dispositivos
* Cada dispositivo opera independientemente
* I/O requests pueden ser realizadas en paralelo
## RAID 5
* Striping a nivel de bloqueo
* Pariedad distribuida
* Provee tolerancia a fallas incluso si dos discos fallan
* Distribuye la pariedad y la data a través de todos los dispositivos
* El array no es destruido por un solo fallo
* Requiere al menos dos discos
* Buen rendimiento, buena redundancia
* Lee rápido, escribe lento
* Numero total de espacio disponible es: (numero de Drives - 1)*tamaño del drive mas pequeño
Entre mas se usen los dispositivos mas eficiente se vuelve su espacio, sin perder redundancia
* El arreglo puede sobrevivir sin dispositivos, pero es lento, los datos deben reconstruirse durante el proceso
* Usa XOR para reconstruir datos y crear strings de pariedad
* ¿Como se pueden reconstruir los discos perdidos?
  * Aplique XOR a los bloques restantes
## RAID 6