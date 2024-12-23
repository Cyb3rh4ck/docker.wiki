
Instalar Apache Kafka usando Docker es un proceso sencillo que implica descargar imágenes de Docker y configurar contenedores. A continuación, te explico paso a paso cómo hacerlo:

---

### **Paso 1: Instalar Docker**
Antes de comenzar, asegúrate de tener Docker instalado en tu máquina. Si no lo tienes, sigue estos pasos:
1. **Descarga Docker Desktop** desde su página oficial: [[Docker](https://www.docker.com/)](https://www.docker.com/).
2. Instálalo según las instrucciones de tu sistema operativo.
3. Verifica la instalación ejecutando en tu terminal:
   ```bash
   docker --version
   ```

---

### **Paso 2: Descargar una imagen de Kafka**
Kafka necesita **Zookeeper** para funcionar, pero existen imágenes de Docker que integran ambos. La más popular es la de **Confluent**. Vamos a usarla.

---

### **Paso 3: Crear un archivo `docker-compose.yml`**
Crea un archivo `docker-compose.yml` para gestionar los servicios de Kafka y Zookeeper.

1. En un directorio de tu elección, crea el archivo:
   ```bash
   touch docker-compose.yml
   ```
2. Abre el archivo en un editor de texto y pega lo siguiente:
   ```yaml
   version: '3.8'
   services:
     zookeeper:
       image: confluentinc/cp-zookeeper:latest
       container_name: zookeeper
       ports:
         - "2181:2181"
       environment:
         ZOOKEEPER_CLIENT_PORT: 2181
         ZOOKEEPER_TICK_TIME: 2000

     kafka:
       image: confluentinc/cp-kafka:latest
       container_name: kafka
       ports:
         - "9092:9092"
       environment:
         KAFKA_BROKER_ID: 1
         KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
         KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
         KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
       depends_on:
         - zookeeper
   ```

---

### **Paso 4: Ejecutar los contenedores**
1. Abre una terminal en el directorio donde guardaste el archivo `docker-compose.yml`.
2. Ejecuta el siguiente comando para iniciar Kafka y Zookeeper:
   ```bash
   docker-compose up -d
   ```
   Este comando descargará las imágenes necesarias y levantará los contenedores en segundo plano.

3. Verifica que los contenedores estén en ejecución:
   ```bash
   docker ps
   ```

---

### **Paso 5: Probar Kafka**
Una vez que los servicios estén corriendo, puedes interactuar con Kafka:

#### **Conectarte al contenedor de Kafka:**
```bash
docker exec -it kafka bash
```

#### **Crear un topic:**
Dentro del contenedor, ejecuta:
```bash
kafka-topics --create --topic prueba --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

#### **Listar topics:**
```bash
kafka-topics --list --bootstrap-server localhost:9092
```

#### **Producir un mensaje:**
```bash
kafka-console-producer --topic prueba --bootstrap-server localhost:9092
```
Escribe mensajes y presiona `Enter` para enviarlos.

#### **Consumir mensajes:**
En otra terminal, ejecuta:
```bash
kafka-console-consumer --topic prueba --bootstrap-server localhost:9092 --from-beginning
```

---

### **Paso 6: Detener los contenedores**
Cuando termines, puedes detener los servicios con:
```bash
docker-compose down
```

---

### **Notas Adicionales**
- Si necesitas persistencia de datos, puedes configurar volúmenes en el archivo `docker-compose.yml`.
- Para entornos de producción, considera usar herramientas de monitoreo y ajustar configuraciones de rendimiento.

¿Te gustaría más detalles sobre alguno de los pasos? 😊