## Resumen de los cambios en Kafka (Docker Compose)
✅ 1. Agregamos un tercer nodo de Kafka y Zookeeper

Ahora Kafka tiene tres brokers (kafka-1, kafka-2, kafka-3), lo que cumple con la arquitectura requerida.
También agregamos tres nodos de Zookeeper para garantizar estabilidad.
✅ 2. Ajustamos los puertos de Kafka

Cada broker tiene un puerto específico para evitar conflictos:
kafka-1 → 29092
kafka-2 → 39092
kafka-3 → 49092
✅ 3. Corregimos el puerto de Kafka-UI

Antes usaba 8080 (que ya usa tu microservicio).
Ahora usa 9090 para evitar conflictos.
✅ 4. Agregamos persistencia en Oracle DB

Se incluyó un contenedor de Oracle Database (oracle-db) con volúmenes para no perder datos.