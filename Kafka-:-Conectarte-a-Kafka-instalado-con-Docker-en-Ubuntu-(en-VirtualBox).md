Si tienes Kafka instalado con Docker en Ubuntu (en VirtualBox), necesitas configurar correctamente los contenedores y la red para que Kafka sea accesible desde tu máquina huésped. Aquí están los pasos detallados para asegurarte de que funcione correctamente:

---

### **1. Verificar la Configuración del Contenedor Kafka**
Cuando se ejecuta Kafka en Docker, debes asegurarte de que los puertos relevantes están mapeados correctamente entre el contenedor y el host (en este caso, la máquina virtual).

#### **Ejemplo Básico de `docker-compose.yml` para Kafka**
Asegúrate de que tu archivo `docker-compose.yml` esté configurado para mapear el puerto `9092` al host.

```yaml
version: '3'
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
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://<IP_VM>:9092
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
```

#### **Puntos Clave**:
1. **`KAFKA_ADVERTISED_LISTENERS`**:
   - Cambia `<IP_VM>` por la dirección IP de tu máquina virtual Ubuntu en la red.
   - Por ejemplo, si la VM tiene la IP `192.168.1.100`, usa:  
     `PLAINTEXT://192.168.1.100:9092`.

2. **`KAFKA_LISTENERS`**:
   - Esto asegura que Kafka escuche conexiones en todas las interfaces dentro del contenedor.

3. **Mapeo de Puertos**:
   - `ports: "9092:9092"` mapea el puerto 9092 del contenedor al puerto 9092 de la máquina virtual.

---

### **2. Configurar la Red de VirtualBox**

#### **Opción 1: Adaptador en Modo Puente (Bridged Adapter)**
Este método conecta la máquina virtual directamente a la red física, asignándole su propia dirección IP.

1. Abre la configuración de VirtualBox para tu máquina virtual.
2. Ve a la pestaña **Red**.
3. Cambia el adaptador a **Adaptador Puente (Bridged Adapter)**.
4. Reinicia la máquina virtual.
5. Obtén la IP de la máquina virtual:
   ```bash
   ifconfig
   ```
   Busca la IP asignada, por ejemplo, `192.168.1.100`.

#### **Opción 2: NAT con Reglas de Redirección de Puertos**
Si no puedes usar un adaptador puente, usa NAT y redirige el puerto `9092`.

1. Ve a la configuración de VirtualBox.
2. En **Red → Avanzado → Reglas de Redirección de Puertos**, agrega una regla:
   - **Protocolo**: TCP
   - **Puerto huésped**: 9092
   - **IP huésped**: Deja en blanco
   - **Puerto invitado**: 9092

Con esta configuración, las solicitudes al puerto `9092` de la máquina huésped se redirigirán al puerto `9092` de la máquina virtual.

---

### **3. Probar la Conexión Desde la Máquina Huésped**

#### **Instalar Herramientas Kafka**
En la máquina huésped (tu máquina física), asegúrate de tener instaladas las herramientas de cliente de Kafka. Por ejemplo:
1. Descarga Kafka desde [[Apache Kafka Downloads](https://kafka.apache.org/downloads)](https://kafka.apache.org/downloads).
2. Extrae el archivo y usa las herramientas `kafka-console-producer.sh` y `kafka-console-consumer.sh`.

#### **Probar el Productor y Consumidor**
Desde la máquina huésped, prueba conectarte a Kafka en la VM.

1. **Iniciar un productor**:
   ```bash
   ./bin/kafka-console-producer.sh --broker-list <IP_VM>:9092 --topic test
   ```
   Reemplaza `<IP_VM>` con la IP de tu máquina virtual.

2. **Iniciar un consumidor**:
   En otra terminal:
   ```bash
   ./bin/kafka-console-consumer.sh --bootstrap-server <IP_VM>:9092 --topic test --from-beginning
   ```

3. Envía mensajes desde el productor y verifica que los recibes en el consumidor.

---

### **4. Verificar Configuración y Logs**

#### **Verificar el Contenedor Kafka**
Asegúrate de que el contenedor Kafka está corriendo y escuchando en el puerto `9092`:
```bash
docker ps
```

Revisa los logs del contenedor Kafka para confirmar que está configurado correctamente:
```bash
docker logs kafka
```

#### **Verificar Puertos y Conexiones**
1. **Desde la VM**, verifica que Kafka está escuchando:
   ```bash
   netstat -tuln | grep 9092
   ```

2. **Desde la máquina huésped**, prueba la conectividad con `telnet` o `nc`:
   ```bash
   telnet <IP_VM> 9092
   ```

---

### **Notas Adicionales**

- **Firewall**:
  Asegúrate de que no haya un firewall en la máquina virtual bloqueando el puerto `9092`. Si usas `ufw`, permite el puerto:
  ```bash
  sudo ufw allow 9092
  ```

- **Advertised Listeners**:
  Si necesitas acceder a Kafka desde varias redes o direcciones (por ejemplo, desde dentro del contenedor y desde la máquina huésped), configura varios `advertised.listeners` con diferentes direcciones.

---

### **Resumen**

1. Configura el archivo `docker-compose.yml` con los puertos y `KAFKA_ADVERTISED_LISTENERS` correctamente.
2. Asegúrate de que la máquina virtual tenga una red configurada que permita la comunicación con la máquina huésped (modo puente o NAT con redirección de puertos).
3. Verifica la conectividad y los logs para solucionar problemas.

Con estos pasos, deberías poder conectarte a Kafka desde tu máquina huésped.