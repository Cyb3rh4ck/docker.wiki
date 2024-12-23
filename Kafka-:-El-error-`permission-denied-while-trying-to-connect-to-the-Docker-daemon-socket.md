El error `permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock` ocurre porque el usuario que está ejecutando el comando no tiene los permisos necesarios para comunicarse con el daemon de Docker.

---

### **Causas comunes**
1. **El usuario no pertenece al grupo `docker`**.
   - El socket `docker.sock` suele ser accesible solo para los usuarios del grupo `docker`.
2. **Docker no está ejecutándose**.
   - Es posible que el daemon de Docker no esté iniciado.

---

### **Soluciones**

#### **1. Verificar si Docker está corriendo**
Primero, asegúrate de que Docker está en ejecución:
```bash
sudo systemctl status docker
```
- Si Docker no está corriendo, inicia el servicio:
  ```bash
  sudo systemctl start docker
  ```

---

#### **2. Ejecutar el comando como superusuario**
Si necesitas ejecutar el comando inmediatamente, puedes usar `sudo`:
```bash
sudo docker-compose up -d
```

**Nota**: Esto resuelve el problema temporalmente, pero no es la mejor práctica ejecutar Docker como `root`.

---

#### **3. Agregar tu usuario al grupo `docker`**
Este es el método recomendado para evitar usar `sudo` cada vez.

1. **Agregar el usuario al grupo `docker`**:
   ```bash
   sudo usermod -aG docker $USER
   ```

2. **Cerrar sesión y volver a iniciar sesión**:
   - Esto es necesario para que los cambios en el grupo tomen efecto.

3. **Verificar que ahora puedes ejecutar Docker sin `sudo`**:
   ```bash
   docker-compose up -d
   ```

---

#### **4. Verificar los permisos del socket `docker.sock`**
El socket de Docker puede tener permisos restrictivos. Verifica los permisos con:
```bash
ls -l /var/run/docker.sock
```

Deberías ver algo como esto:
```
srw-rw---- 1 root docker 0 Dec 23 10:00 /var/run/docker.sock
```

- Si el grupo no es `docker` o los permisos no son correctos, puedes ajustarlos:
  ```bash
  sudo chown root:docker /var/run/docker.sock
  sudo chmod 660 /var/run/docker.sock
  ```

---

#### **5. (Opcional) Instalar `docker-compose` como un binario independiente**
Si estás usando una versión antigua de `docker-compose`, asegúrate de que está correctamente instalada. Las versiones recientes usan `docker compose` como parte del plugin CLI de Docker.

Puedes instalarlo usando:
```bash
sudo apt update
sudo apt install docker-compose-plugin
```

Luego, usa el comando:
```bash
docker compose up -d
```

---

### **Solución rápida**
El problema más común es que el usuario no pertenece al grupo `docker`. Siguiendo estos pasos generalmente se resuelve:
```bash
sudo usermod -aG docker $USER
newgrp docker
docker-compose up -d
```

---

### **Verificación final**
Después de aplicar estas soluciones, verifica que todo funciona correctamente:
1. Ejecuta el siguiente comando:
   ```bash
   docker ps
   ```
   Si puedes listar los contenedores sin errores, el problema está resuelto.
2. Prueba levantar tu stack:
   ```bash
   docker-compose up -d
   ``` 

Si sigues teniendo problemas, verifica los logs de Docker para más detalles:
```bash
sudo journalctl -u docker
```