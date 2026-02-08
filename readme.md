# 📋 Trabajo de Docker: Sistema de Gestión de Tareas

## Objetivo General
Crear una aplicación web completa usando Docker Compose que permita gestionar una lista de tareas (To-Do List). La aplicación consta de un **frontend** (Nginx), un **backend** (Node.js) y una **base de datos PostgreSQL**, todos orquestados mediante Docker Compose.

---

## 🏗️ Estructura del Proyecto
La organización de los archivos en el repositorio es la siguiente:
* **`backend/`**: Código fuente de la API REST y su Dockerfile.
* **`frontend/`**: Archivos estáticos (HTML, CSS, JS) y su Dockerfile.
* **`docker-compose.yml`**: Configuración de la orquestación de los tres servicios.
* **`.env`**: Archivo con las credenciales y variables de entorno.
* **`.env.example`**: Plantilla de configuración de ejemplo.

---

## 🛠️ Explicación de los Servicios

### 1. Frontend (Nginx)
* **Función**: Servidor web que sirve archivos estáticos (HTML, CSS, JavaScript).
* **Puerto**: Expuesto en el puerto **8080** del host.
* **Variables**: No requiere variables de entorno directas.

### 2. Backend (Node.js)
* **Función**: API REST que gestiona las operaciones CRUD para las tareas.
* **Puerto**: Expuesto en el puerto **4000** del host.
* **Variables**: Utiliza credenciales de BD y puerto definidas en el archivo `.env`.

### 3. Base de Datos (PostgreSQL)
* **Función**: Almacena las tareas de forma persistente.
* **Puerto**: Interno **5432** (no expuesto al exterior por seguridad).
* **Variables**: Configurada con credenciales de usuario y base de datos desde el `.env`.

---

## 💾 Gestión de Volúmenes
Se han implementado dos tipos de volúmenes según los requerimientos:

1.  **Volumen gestionado por Docker (`postgres-data`)**:
    * Montado en `/var/lib/postgresql/data`.
    * Garantiza la persistencia de los datos aunque el contenedor se elimine.
2.  **Bind mount**:
    * Monta el directorio local `./frontend` en `/usr/share/nginx/html`.
    * Configurado como **solo lectura (`ro`)**.
    * Permite el desarrollo en tiempo real sin reconstruir la imagen.

---

## 🌐 Red Personalizada
Se ha creado una red bridge personalizada llamada **`todo-network`**:
* El **backend** y la **base de datos** están conectados a esta red para una comunicación segura.
* El **frontend NO está conectado** a esta red interna, cumpliendo con los requisitos de aislamiento de seguridad.



---

## 🔌 Tabla de Puertos Expuestos

| Servicio | Puerto Host (Local) | Puerto Contenedor | Acceso |
| :--- | :--- | :--- | :--- |
| **Frontend** | 8080 | 80 | `http://localhost:8080` |
| **Backend** | 4000 | 4000 | `http://localhost:4000` |
| **Database** | N/A | 5432 | Solo interno (red privada) |

---

## ⚙️ Configuración del `.env`
Es necesario crear un archivo `.env` en la raíz con las siguientes variables:

```env
POSTGRES_USER=todouser
POSTGRES_PASSWORD=todopass
POSTGRES_DB=tododb
DB_HOST=database
DB_PORT=5432
BACKEND_PORT=4000