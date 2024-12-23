### Conectarte al contenedor de Kafka:
`docker exec -it kafka bash`

### Crear un topic
Dentro del contenedor, ejecuta:

`kafka-topics --create --topic prueba --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1`

### Listar topics:

`kafka-topics --list --bootstrap-server localhost:9092`