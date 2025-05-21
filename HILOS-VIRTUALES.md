# TRABAJO DE CONSULTA
## NOMBRE: John Paul Saritama Saritama
![image](https://github.com/user-attachments/assets/c282fdb7-107d-43ac-a99b-f838f7b1803a)
# INTRODUCCION
## **Hilos virtuales**
![image](https://github.com/user-attachments/assets/7181ab3e-0c11-4164-bf68-fdf5f9876da1)


La tecnología cada día se va superando y con esto la necesidad de manejar múltiples tareas concurrentes de una manera eficiente.

En el lenguaje de Java se implanto una nueva característica que se llama Virtual Threads esto como parte del proyecto Loom. Con esta nueva característica lo que se busca es mejorar el desarrollo de aplicaciones altamente concurrentes y manteniendo su fácil modelo de programación de hilos, pero resolviendo las limitaciones de escalabilidad.

Los virtual threads son hilos ligeros gestionados por la máquina virtual (JVM) y no directamente por el sistema operativo, lo que permite crear y manejar millones de ellos con bajo consumo de recursos.

## Máquina Virtual (JVM) 
![image](https://github.com/user-attachments/assets/38f6ead6-14dc-4cd8-a97f-e4734b596741)

LA JVM(JAVA Virtual Machine)es una máquina virtual que permite ejecutar programas escritos en Java. Su función principal es interpretar o compilar en tiempo de ejecución (JIT - Just-In-Time) el bytecode (.class) generado por el compilador Java y ejecutarlo en la plataforma donde se está corriendo, sin necesidad de recompilar el programa para cada sistema operativo.

Principales responsabilidades de la JVM:
* Carga de clases
* Ejecución del código
* Gestión de memoria
* Manejo de hilos
* Seguridad y aislamiento

## Máquina Virtual (JVM) y Hilos Virtuales

Los virtual threads son una evolución en la forma en que la JVM gestiona la concurrencia:

* Son creados y gestionados completamente dentro de la JVM, sin depender directamente del sistema operativo.

* Permiten la suspensión y reanudación eficiente del código, ideal para operaciones bloqueantes (como I/O).

* Se pueden ejecutar millones de virtual threads en paralelo porque son muy livianos en comparación con los hilos del sistema operativo.

* La JVM decide cuándo asociar temporalmente un carrier thread (hilo real) a una virtual thread para que esta pueda ejecutar una tarea.

# CONCEPTOS FUNDAMENTALES

## Carrier Threads vs Virtual Threads
| Característica        | Carrier Threads (Platform Threads)                              | Virtual Threads (Project Loom)                                      |
|-----------------------|------------------------------------------------------------------|----------------------------------------------------------------------|
| Implementación        | Hilos tradicionales de Java, ligados al sistema operativo       | Hilos gestionados por la JVM                                        |
| Relación con SO       | Cada hilo Java se asigna directamente a un hilo del sistema     | No están permanentemente ligados a hilos del sistema operativo      |
| Costo de creación     | Alto, debido al uso de recursos del sistema                     | Bajo, mucho más ligeros en términos de recursos                     |
| Escalabilidad         | Limitada por los recursos del sistema                           | Altamente escalables, miles o millones pueden coexistir             |
| Comportamiento en bloqueo | Ocupa el hilo del sistema mientras está bloqueado              | Libera el hilo del sistema al bloquearse, permitiendo reutilización |
| Disponibilidad        | Disponible desde siempre en Java                                | Introducidos con Project Loom (desde Java 19 como preview)          |

