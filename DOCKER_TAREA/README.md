# 🚀 Proyecto Docker Swarm - Clúster de Microservicios

## 📁 Estructura del Proyecto

```bash
DOCKER_TAREA/
│
├── docker-compose.yml
├── index.html
└── README.md
```

Todo el proyecto se organizó dentro de esta carpeta para mantener orden y facilitar la reproducción del entorno.

---

# 🎯 Objetivo del Proyecto

Implementar un clúster distribuido con Docker Swarm que permita desplegar múltiples servicios:

* Frontend (Nginx)
* Backend (Node.js)
* Base de datos (MySQL)
* Cache (Redis)
* Visualizador del clúster

---

# 🖥️ Infraestructura Utilizada

Se trabajó con 3 máquinas virtuales:

* **Manager:** santiago-virtual-machine
* **Worker 1:** computadora1-virtual-machine
* **Worker 2:** computadora2-virtual-machine

---

# ⚙️ 1. Instalación de Docker

En cada máquina se ejecutaron los siguientes comandos:

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
```

Verificación:

```bash
docker --version
```

---

# ⚙️ 2. Inicialización del Clúster Swarm

En la máquina principal (manager):

```bash
docker swarm init
```

Este comando genera un token necesario para conectar los nodos worker.

---

# ⚙️ 3. Unión de los Workers

En cada máquina worker se ejecuta el comando proporcionado por el manager:

```bash
docker swarm join --token <TOKEN> <IP_MANAGER>:2377
```

Verificación desde el manager:

```bash
docker node ls
```

---

# ⚙️ 4. Creación del Frontend

Se creó un archivo `index.html` básico que funciona como dashboard del sistema:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Docker Swarm</title>
</head>
<body>
  <h1>Docker Swarm Funcionando</h1>
</body>
</html>
```

---

# ⚙️ 5. Construcción de Imagen Personalizada

Se utilizó Nginx como base para servir el frontend:

```bash
docker build -t mi_frontend:1.0 .
```

Verificación:

```bash
docker images
```

---

# ⚙️ 6. Configuración del docker-compose.yml

Se definieron los siguientes servicios:

* **frontend:** servidor web (Nginx)
* **backend:** servicio simulado en Node.js
* **database:** MySQL
* **cache:** Redis
* **visualizer:** herramienta gráfica del clúster

---

# ⚙️ 7. Despliegue del Stack

```bash
docker stack deploy -c docker-compose.yml mi_stack
```

Verificación:

```bash
docker service ls
```

---

# ⚙️ 8. Escalado de Servicios

Docker Swarm permite escalar servicios fácilmente:

```bash
docker service scale mi_stack_backend=4
```

Verificación:

```bash
docker service ps mi_stack_backend
```

---

# ⚙️ 9. Monitoreo del Clúster

Se utilizó el visualizador de Docker:

```
http://<IP_MANAGER>:8081
```

Permite observar:

* Distribución de contenedores
* Estado de los nodos
* Réplicas activas

---

# ⚙️ 10. Verificación del Frontend

Debido a limitaciones de red en entornos virtualizados, se verificó mediante:

```bash
curl http://localhost:8080
```

Esto confirmó que el servicio frontend estaba activo y respondiendo correctamente.

---

# 🧠 Problemas y Soluciones

### 🔴 Error de volúmenes en Docker Swarm

* Problema: rutas locales no compartidas entre nodos
* Solución: uso de imagen personalizada con archivos incluidos

---

### 🔴 Imagen no disponible en todos los nodos

* Problema: la imagen solo existía en el manager
* Solución: ejecución restringida al nodo manager

---

### 🔴 Acceso desde navegador

* Problema: restricciones de red en máquinas virtuales
* Solución: verificación mediante `curl`

---

# 🏗️ Arquitectura del Sistema

El sistema implementa una arquitectura distribuida basada en microservicios:

* Frontend → interfaz web (Nginx)
* Backend → lógica de aplicación (Node.js)
* Database → almacenamiento (MySQL)
* Cache → optimización (Redis)
* Orquestador → Docker Swarm

---

# 📊 Estado Final

* 3 nodos activos en el clúster
* Servicios desplegados correctamente
* Réplicas funcionando
* Comunicación interna estable

---

# 📌 Conclusión

Se logró implementar un entorno distribuido funcional utilizando Docker Swarm, demostrando:

* Orquestación de contenedores
* Escalabilidad de servicios
* Gestión de múltiples nodos

Este proyecto refleja una base sólida para sistemas modernos basados en microservicios.

---

# 📎 Notas Finales

El proyecto fue organizado dentro de la carpeta `DOCKER_TAREA` para mantener una estructura clara y facilitar su reutilización.

---

# 👨💻 Autor

Proyecto académico - Docker Swarm -Santiago Salas
