# Carrier Threads vs Virtual Threads
| Característica        | Carrier Threads (Platform Threads)                              | Virtual Threads (Project Loom)                                      |
|-----------------------|------------------------------------------------------------------|----------------------------------------------------------------------|
| Implementación        | Hilos tradicionales de Java, ligados al sistema operativo       | Hilos gestionados por la JVM                                        |
| Relación con SO       | Cada hilo Java se asigna directamente a un hilo del sistema     | No están permanentemente ligados a hilos del sistema operativo      |
| Costo de creación     | Alto, debido al uso de recursos del sistema                     | Bajo, mucho más ligeros en términos de recursos                     |
| Escalabilidad         | Limitada por los recursos del sistema                           | Altamente escalables, miles o millones pueden coexistir             |
| Comportamiento en bloqueo | Ocupa el hilo del sistema mientras está bloqueado              | Libera el hilo del sistema al bloquearse, permitiendo reutilización |
| Disponibilidad        | Disponible desde siempre en Java                                | Introducidos con Project Loom (desde Java 19 como preview)          |
