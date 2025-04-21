Introducción a PschuC2
PschuC2 es un servidor C2 descentralizado desarrollado en Golang y ZeroMQ. Diseñado para controlar el tráfico de botnets y ejecutar ataques DDoS, ZeroC2 acepta conexiones de Terylene. Utiliza el enrutador y los sockets del editor para comunicarse con las botnets de Terylene. También cuenta con un sistema de monitorización de latidos para rastrear la actividad de las botnets de Terylene y notifica al botmaster si una de ellas deja de funcionar. Es capaz de gestionar múltiples solicitudes sin consumir muchos recursos.

El cero en PschuC2 significa:

Tolerancia cero a fallos
Centralización cero
Aprovisionamiento sin intervención
Introducción a Terylene
Terylene es una versión modificada de la botnet Mirai anterior que utiliza Golang en lugar de C. Incorpora características mejoradas de la versión anterior de Mirai y permite realizar tareas concurrentes. Terylene se autorreplica y puede escanear la red, identificar inicios de sesión SSH débiles e intentar inyectarse directamente en los dispositivos vulnerables, en lugar de enviarlos al C2 para que los infecte. Terylene también puede realizar ataques DDoS más avanzados, adaptables a la seguridad DDoS actual.

Descripción de PschuMq
Zeromq es una biblioteca de mensajería asíncrona rápida de muy bajo nivel que puede gestionar grandes cantidades de conexiones y solicitudes en cuestión de segundos. Logró una tasa de transferencia de 10 000 mensajes por 15 milisegundos, o entre 66 000 y 70 000 mensajes/s con baja latencia, y superó a RabbitMQ, Kafka y muchas otras bibliotecas de red. Además, la biblioteca ligera y de bajo nivel ZeroMQ, desarrollada en C++, minimiza el uso de recursos y mantiene el máximo rendimiento.

El cero en ZeroMq significa:

Cero intermediario
Cero coste
Cero administrador
Bienvenido a la infraestructura PschuC2