# TRABAJO DE CONSULTA
## NOMBRE: John Paul Saritama Saritama
![image](https://github.com/user-attachments/assets/c282fdb7-107d-43ac-a99b-f838f7b1803a)
# INTRODUCCION
## **HILOS VIRTUALES**
![image](https://github.com/user-attachments/assets/7181ab3e-0c11-4164-bf68-fdf5f9876da1)


La tecnología cada día se va superando y con esto la necesidad de manejar múltiples tareas concurrentes de una manera eficiente.

En el lenguaje de Java se implanto una nueva característica que se llama Virtual Threads esto como parte del proyecto Loom. Con esta nueva característica lo que se busca es mejorar el desarrollo de aplicaciones altamente concurrentes y manteniendo su fácil modelo de programación de hilos, pero resolviendo las limitaciones de escalabilidad.

Los virtual threads son hilos ligeros gestionados por la máquina virtual (JVM) y no directamente por el sistema operativo, lo que permite crear y manejar millones de ellos con bajo consumo de recursos.

## MAQUINA VIRTUAL (JVM) 
![image](https://github.com/user-attachments/assets/38f6ead6-14dc-4cd8-a97f-e4734b596741)

LA JVM(JAVA Virtual Machine)es una máquina virtual que permite ejecutar programas escritos en Java. Su función principal es interpretar o compilar en tiempo de ejecución (JIT - Just-In-Time) el bytecode (.class) generado por el compilador Java y ejecutarlo en la plataforma donde se está corriendo, sin necesidad de recompilar el programa para cada sistema operativo.

Principales responsabilidades de la JVM:
* Carga de clases
* Ejecución del código
* Gestión de memoria
* Manejo de hilos
* Seguridad y aislamiento

## MAQUINA VIRTUAL (JVM) Y HILOS VIRTUALES

Los virtual threads son una evolución en la forma en que la JVM gestiona la concurrencia:

* Son creados y gestionados completamente dentro de la JVM, sin depender directamente del sistema operativo.

* Permiten la suspensión y reanudación eficiente del código, ideal para operaciones bloqueantes (como I/O).

* Se pueden ejecutar millones de virtual threads en paralelo porque son muy livianos en comparación con los hilos del sistema operativo.

* La JVM decide cuándo asociar temporalmente un carrier thread (hilo real) a una virtual thread para que esta pueda ejecutar una tarea.

# CONCEPTOS FUNDAMENTALES
## CONCEPTOS FUNDAMENTALES DE CARRIER THREADS Y VIRTUAL THREADS
| Concepto            | Carrier Thread                        | Virtual Thread                            |
| ------------------- | ------------------------------------- | ----------------------------------------- |
| ¿Qué es?            | Hilo real del sistema operativo       | Hilo ligero gestionado por la JVM         |
| ¿Quién lo gestiona? | El sistema operativo                  | La JVM                                    |
| ¿Cantidad posible?  | Limitada por recursos del sistema     | Millones de posibles hilos                |
| ¿Se bloquea?        | Sí, y consume recursos mientras tanto | Sí, pero no bloquea el hilo físico        |
| ¿Uso?               | Ejecuta código de virtual threads     | Representa una unidad de ejecución lógica |

## CARRIER THREADS VS VIRTUAL THREADS
| Característica                         | Carrier Threads                                                    | Virtual Threads                                                     |
|----------------------------------------|--------------------------------------------------------------------|----------------------------------------------------------------------|
| Definición                             | Hilos del sistema operativo (OS threads) gestionados por la JVM    | Hilos ligeros gestionados íntegramente por la JVM                   |
| Relación con OS Threads                | Cada uno es un hilo real del sistema operativo                     | No están ligados permanentemente a un hilo del sistema operativo    |
| Uso principal                          | Ejecutar código de virtual threads                                 | Ejecutar tareas concurrentes con bajo coste                         |
| Montaje/Desmontaje                    | Una virtual thread se monta sobre un carrier thread al ejecutarse, y se desmonta al bloquearse | Se montan temporalmente sobre carrier threads solo cuando se ejecutan |
| Comportamiento ante bloqueo            | Si la virtual thread se bloquea, libera el carrier thread          | Al bloquearse, no ocupan hilos físicos                              |
| Coste de creación y mantenimiento      | Alto, limitado por recursos del sistema                            | Muy bajo, se pueden crear millones                                   |
| Escenarios ideales                     | Útil como soporte de ejecución de múltiples virtual threads        | Ideal para aplicaciones con muchas tareas I/O bloqueantes           |
| Eficiencia                             | Limitada por el número de hilos del sistema operativo              | Altamente eficiente en términos de uso de CPU y memoria             |


## BLOQUEOS Y ESCALABILIDAD
En el modelo de concurrencia tradicional en Java, cada hilo de ejecución (Thread) está directamente respaldado por un hilo del sistema operativo. Cuando una operación bloqueante ocurre como una lectura de red o de disco, ese hilo del sistema permanece ocupado, lo que consume recursos del sistema incluso si está inactivo.

Este enfoque tiene una limitación significativa de escalabilidad, ya que:

* El número de hilos que el sistema operativo puede manejar eficientemente es limitado.

* Crear y mantener miles de hilos pesados implica un alto consumo de memoria y CPU.

* Cada operación bloqueante impide que ese hilo realice otras tareas mientras espera.

En cambio con los virtual threads, estas limitaciones desaparecen:

* Cuando una virtual thread encuentra una operación bloqueante (como I/O), la JVM puede suspenderla de manera cooperativa y liberar el carrier thread que la estaba ejecutando.

* Este carrier thread queda libre para ejecutar otras virtual threads activas.

* Esto permite manejar decenas o cientos de miles de tareas concurrentes sin saturar los recursos del sistema operativo.

## CREACIÓN Y GESTIÓN DE VIRTUAL THREADS

Java ha incorporado nuevas APIs y mejoras al lenguaje para facilitar el uso de estos hilos ligeros, manteniendo la compatibilidad con el modelo de concurrencia actual.

**Creación directa con Thread.startVirtualThread**

Java introduce una nueva forma de crear virtual threads sin necesidad de gestionar manualmente Runnable o Executors:

```java

Thread.startVirtualThread(() -> {
    // Código concurrente
    
});
```

* Esta instrucción crea y lanza automáticamente una virtual thread.

* El código dentro del bloque Runnable se ejecuta de forma concurrente.Cuando se bloquea por I/O, la JVM puede suspender la ejecución y liberar el carrier thread asociado.


**Uso con Executors.newVirtualThreadPerTaskExecutor()**

Para tareas más estructuradas o múltiples hilos, se puede utilizar un ExecutorService especializado:

```java
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

executor.submit(() -> {
    // codigo de tarea concurrente
});

```
* Este ExecutorService crea una nueva virtual thread para cada tarea enviada.

* Se comporta como un Executor tradicional, pero con hilos virtuales en lugar de hilos del sistema.

* Es ideal para manejar muchas tareas concurrentes de forma simple y escalable.

###  Características clave en su gestión:
* Bajo costo: Crear una virtual thread es miles de veces más barato que un hilo del sistema operativo.

* No necesitan pools complejos: Dado que son tan baratos, se pueden crear y destruir sin preocuparse por el reciclaje de hilos como con ThreadPoolExecutor.

* Integración fluida: Usan las mismas interfaces (Runnable, Callable, ExecutorService) que los hilos tradicionales.

* Depuración y seguimiento mejorados: Las herramientas del JDK como jstack y los IDEs modernos ya ofrecen soporte para visualizar y depurar virtual threads.



# VENTAJAS Y DESVENTAJAS
![image](https://github.com/user-attachments/assets/f2e66219-29fb-406c-8492-15691cb7ca45)


| Ventajas                                                                                             | Desventajas                                                                                                                |
|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Alta escalabilidad que permite ejecutar millones de tareas concurrentes.                               | No todas las bibliotecas son compatibles, algunas bibliotecas realizan bloqueos nativos que no cooperan con los virtual threads. |
| Modelo de programación simple es decir usa el mismo modelo de hilos tradicional.                            | Desempeño variable en ciertas cargas. No siempre supera al modelo tradicional si la carga no es intensamente concurrente.       |
| Reducción de uso de recursos lo que lleva a menor consumo de memoria y CPU.                                        | Complejidad en herramientas de monitoreo porque el seguimiento de millones de virtual threads puede ser un reto.                      |
| Bloqueo eficiente que evita que las operaciones bloqueantes consuman recursos valiosos.                |                                                                                                                            |
| Integración con APIs existente para una mejorar compatibilidad con la mayoría del código actual.                       |                                                                                                                            |

# ESCENARIOS IDEALES PARA VIRTUAL THREADS
Los virtual threads son especialmente útiles en aplicaciones donde la concurrencia es alta y las operaciones tienden a bloquearse esperando resultados externos. Por eso creo que estos serian sus escenarios ideales:

 *  Aplicaciones web y microservicios que manejan grandes volúmenes de solicitudes concurrentes, como servidores HTTP. Al utilizar virtual threads, es posible atender miles de peticiones simultáneas sin agotar los recursos del sistema.

 *  Tareas intensivas en operaciones de entrada/salida (I/O), como el acceso a bases de datos, la lectura o escritura de archivos, y las llamadas a servicios externos a través de APIs. Estas operaciones suelen provocar bloqueos, y los virtual threads permiten suspender la tarea sin ocupar un hilo físico mientras se espera la respuesta.

 *  Sistemas altamente concurrentes o reactivos, donde la cantidad de tareas activas supera con diferencia el número de núcleos disponibles. Los virtual threads permiten escalar fácilmente sin necesidad de una arquitectura compleja.

# LENGUAJES DE PROGRAMACIÓN CON IDEAS SIMILARES

Aunque los virtual threads son una innovación importante en el ecosistema Java, la idea de hilos ligeros o concurrencia gestionada por el runtime no es nueva. Otros lenguajes modernos ya han implementado mecanismos similares:

* Python: Mediante el uso de async / await y bibliotecas como asyncio, permite gestionar muchas operaciones concurrentes, especialmente para I/O. Sin embargo, Python no tiene múltiples hilos reales de ejecución por las limitaciones del GIL (Global Interpreter Lock), lo que limita su uso para tareas intensivas en CPU.

* JavaScript / Node.js: Utiliza un modelo basado en event loop y callbacks asincrónicos, que también permite manejar muchas tareas concurrentes sin múltiples hilos del sistema operativo. Aunque eficiente para I/O, puede ser complejo de manejar en aplicaciones más estructuradas.

# OPINIÓN PERSONAL SOBRE EL FUTURO DE LA PROPUESTA
Para mi 
