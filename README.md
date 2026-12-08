# Aparcamiento

- simula el funcionamiento de un aparcamiento con un número limitado de plazas, al que llegan 20 coches por dos puertas diferentes. Cada coche espera hasta que haya una plaza libre, permanece aparcado durante un tiempo aleatorio y después abandona el aparcamiento.

## Grupo

| Nombre      | Qué ha hecho |
|-------------|--------------|
| Miguel Cruz | Clases ParkingSimulation, ParkingLot, Fase 1, 2, 5, Relleno de README en grupo    |
| Erik Calina | Clases ParkingSimulation, ParkingLot, Fase 3, 5, Relleno de README en grupo |
| Victor Martínez | Clase ParkingSimulation, Fase 4, 5, Relleno de README en grupo    | 

## Cómo se ejecuta

- Es necesario tener instalado Java JDK 17 o superior.
- Abrir el proyecto en IntelliJ IDEA.
- Abrir la clase ParkingSimulation.java.
- Pulsar el botón verde de ejecución situado junto al método main().

## Hilos y recursos compartidos

| Hilo | Qué hace | Qué comparte | Cómo se sincroniza |
|---|---|---|---|
| main | Crea el aparcamiento, genera los coches y los envía al grupo de hilos. También espera entre la llegada de cada coche y, al finalizar, muestra el resumen. | Comparte el objeto ParkingLot con los demás hilos. | Utiliza ExecutorService para gestionar los hilos y espera a que terminen mediante try-with-resources. |
| Grupo de hilos de los coches | Cada hilo representa un coche. Intenta entrar al aparcamiento, espera una plaza libre, permanece aparcado y finalmente sale. | Comparten el objeto ParkingLot, sus estadísticas y el semáforo de las plazas. | Utilizan Semaphore para controlar el acceso a las plazas y variables atómicas y ConcurrentHashMap para actualizar las estadísticas de forma segura. |
| Hilo del informe | Utilizan Semaphore para controlar el acceso a las plazas y variables atómicas y ConcurrentHashMap para actualizar las estadísticas de forma segura. | Comparte el objeto ParkingLot y consulta sus estadísticas. | Utiliza ScheduledExecutorService para ejecutar los informes periódicamente. Las estadísticas se consultan mediante variables atómicas. |

- La clase ParkingLot es segura para hilos porque utiliza mecanismos de sincronización que permiten que varios hilos accedan a sus recursos compartidos:
- Semaphore: controla el número de coches que pueden ocupar el aparcamiento al mismo tiempo
- AtomicInteger: permite modificar las estadísticas de forma segura entre varios hilos.
- ConcurrenteHashMap: permite actualizar el número de coches que entran por cada puerta de forma concurrente.

- La clase ParkingSimulation organiza la ejecución de los diferentes hilos mediante ExecutorService y ScheduledExecutorService. Las tareas de los coches trabajan sobre el mismo objeto ParkingLot, que es quien se encarga de proteger los recursos compartidos.

## Pruebas realizadas

Cada prueba, repetida al menos tres veces.

| Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|
| Simulación con los valores del enunciado (SPACES = 5, CARS = 20, THREADS = 10). | Han aparcado los 20 coches, 10 por cada puerta, y al terminar no queda nadie dentro ni esperando | La simulación finaliza correctamente. Los 20 coches han salido, se registran 10 entradas por cada puerta y quedan 0 coches dentro y 0 esperando. |
| Simulación con muchos más coches (CARS = 50). | Todos los coches deben conseguir una plaza, aunque tengan que esperar. Al finalizar, no debe quedar ningún coche dentro ni esperando. | Todos los coches terminan aparcando y saliendo correctamente. El aparcamiento gestiona las esperas sin superar su capacidad de 5 plazas. |
| Simulación con una sola plaza (SPACES = 1). | Solo puede haber un coche dentro del aparcamiento al mismo tiempo. Los demás deben esperar hasta que quede libre la plaza. | La simulación funciona correctamente. Los coches entran de uno en uno y no se supera la capacidad del aparcamiento pero tarda bastante más. |
| Simulación con menos hilos (THREADS = 2). | Los coches deben seguir aparcando correctamente, aunque las tareas se ejecuten con menos hilos disponibles. | La simulación finaliza correctamente y todos los coches salen del aparcamiento sin dejar coches pendientes. |

## Depuración

![Captura visualización de Threads.png](Captura%20visualizaci%C3%B3n%20de%20Threads.png)
