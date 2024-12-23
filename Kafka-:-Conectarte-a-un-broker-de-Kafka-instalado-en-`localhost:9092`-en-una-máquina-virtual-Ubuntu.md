Para conectarte a un broker de Kafka instalado en `localhost:9092` en una máquina virtual Ubuntu que ejecuta VirtualBox, necesitas asegurarte de que tu máquina huésped (la máquina física) pueda comunicarse correctamente con la máquina virtual (VM).

---

### **Pasos para Conectar Kafka desde la Máquina Huésped**

1. **Configurar la Red de la VM**:
   - Asegúrate de que la configuración de red de VirtualBox permita la conexión entre la máquina huésped y la VM:
     - Ve a la configuración de VirtualBox para tu máquina virtual.
     - En la pestaña de **Red**, selecciona:
       - **Adaptador puente (Bridged Adapter)** si deseas que la VM esté en la misma red que tu máquina huésped.
       - **Red NAT** con un puerto reenviado, si prefieres esta opción.

     **Para reenviar el puerto (en caso de NAT):**
     - Ve a **Configuración → Red → Avanzado → Reglas de Redirección de Puertos**.
     - Añade una regla:
       - **Protocolo**: TCP
       - **Puerto huésped**: 9092
       - **IP huésped**: Deja en blanco
       - **Puerto invitado**: 9092

2. **Configurar Kafka para Escuchar en Todas las Interfaces**:
   Kafka, por defecto, escucha solo en `localhost`. Para que sea accesible desde la máquina huésped, necesitas configurarlo para escuchar en todas las interfaces de red o en una IP específica.

   - Abre el archivo de configuración de Kafka:
     ```bash
     nano /path/to/kafka/config/server.properties
     ```
   - Encuentra y ajusta estas propiedades:

     ```properties
     listeners=PLAINTEXT://0.0.0.0:9092
     advertised.listeners=PLAINTEXT://<IP_DE_LA_VM>:9092
     ```
     - Reemplaza `<IP_DE_LA_VM>` con la dirección IP de la VM en la red.
     - `listeners`: Configura Kafka para escuchar en todas las interfaces (`0.0.0.0`).
     - `advertised.listeners`: Especifica la dirección IP que los clientes usarán para conectarse.

   - Guarda los cambios y reinicia Kafka:
     ```bash
     ./bin/kafka-server-stop.sh
     ./bin/kafka-server-start.sh -daemon config/server.properties
     ```

3. **Verificar la IP de la Máquina Virtual**:
   - Obtén la IP de tu VM usando:
     ```bash
     ifconfig
     ```
     O, si `ifconfig` no está instalado:
     ```bash
     ip addr show
     ```

   - Nota la IP de la interfaz que usas para conectarte desde la máquina huésped (por ejemplo, `192.168.x.x`).

4. **Probar la Conexión Desde la Máquina Huésped**:
   - Desde tu máquina física, instala las herramientas de cliente de Kafka si no las tienes. Por ejemplo, puedes usar un cliente como `kafka-console-producer.sh` y `kafka-console-consumer.sh`.

   - Prueba la conexión al broker:
     ```bash
     ./bin/kafka-console-producer.sh --broker-list <IP_DE_LA_VM>:9092 --topic test
     ```

   - En otra terminal, ejecuta un consumidor:
     ```bash
     ./bin/kafka-console-consumer.sh --bootstrap-server <IP_DE_LA_VM>:9092 --topic test --from-beginning
     ```

   - Envía mensajes desde el productor y verifica que se reciben en el consumidor.

---

### **Notas Adicionales**

- **Firewall y Puertos**:
  Asegúrate de que no haya un firewall en la máquina virtual que bloquee el puerto `9092`. Puedes desactivar temporalmente el firewall para probar:
  ```bash
  sudo ufw disable
  ```

- **Logs de Kafka**:
  Si encuentras problemas, revisa los logs de Kafka para obtener detalles:
  ```bash
  tail -f /path/to/kafka/logs/server.log
  ```

- **Puertos en Uso**:
  Verifica que ningún otro servicio esté ocupando el puerto `9092`:
  ```bash
  sudo netstat -tuln | grep 9092
  ```

- **Advertised Host**:
  Si planeas acceder a Kafka desde múltiples redes (por ejemplo, tanto desde la máquina huésped como desde dentro de la VM), configura `advertised.listeners` para incluir múltiples direcciones o utiliza un nombre de host accesible desde ambas.

Con estos pasos, deberías poder conectarte a Kafka instalado en una máquina virtual Ubuntu desde tu máquina física.