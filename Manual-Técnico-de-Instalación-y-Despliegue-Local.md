# Manual Técnico de Instalación y Despliegue Local ⚙️
**Plataforma Educativa Reacciona**

## 1. Introducción
Este documento detalla los pasos técnicos necesarios para desplegar la plataforma **Reacciona** en un entorno local. Se cubren los tres componentes principales de la arquitectura: Base de Datos (PostgreSQL), Backend (Spring Boot) y Frontend (Next.js).

## 2. Prerrequisitos del Sistema
Antes de comenzar, asegúrese de tener instalado el siguiente software en el equipo host:

* **Sistema Operativo:** Windows 10/11, macOS o Linux.
* **Java JDK:** Versión 17 (Requerido por `pom.xml`).
* **Node.js:** Versión 18.17 o superior (Requerido por Next.js 15).
* **Gestor de paquetes:** `npm` o `pnpm` (Recomendado `pnpm` según `pnpm-lock.yaml`).
* **Base de Datos:** PostgreSQL 17.
* **Herramientas:** Git y un terminal (PowerShell, Bash, etc.).

---

## 3. Configuración de la Base de Datos 🗄️

El sistema requiere una base de datos PostgreSQL activa.

1.  Abra su cliente de base de datos (pgAdmin, DBeaver o terminal `psql`).
2.  Cree una base de datos vacía llamada `reacciona_db` (o el nombre configurado en su `application.properties`).

```sql
CREATE DATABASE reacciona_db;
```
3. Asegúrese de tener a mano las credenciales de su usuario local (por defecto suele ser usuario: postgres, contraseña: la que configuró al instalar).


## 4. Instalación del Backend (API) ☕
El backend está construido con Java 17 y Spring Boot 3.1.4.

### 4.1. Clonar el repositorio

```bash
git clone https://github.com/leoparodi08/reacciona-backend.git
cd reacciona-backend
git checkout develop  # O la rama main si ya está mergeado
```

### 4.2. Configuración de Variables de Entorno

El proyecto utiliza un archivo application.properties que lee variables del sistema. Para correrlo localmente, tiene dos opciones:

Opción A: Crear un archivo de configuración local

1. Vaya a la carpeta src/main/resources.

2. Cree una copia del archivo `application.properties.example` y renómbrelo a `application.properties` (esto sobreescribirá la configuración por defecto para su entorno local).

3. Edite el archivo con sus datos reales:
```Properties
# Base de datos
spring.datasource.url=jdbc:postgresql://localhost:5432/reacciona_db
spring.datasource.username=postgres
spring.datasource.password=SU_CONTRASENA_POSTGRES

# Servidor (Puerto local estándar)
server.port=8080

# JWT (Invente una clave larga y segura para pruebas)
jwt.secret.key=ESTA_ES_UNA_CLAVE_SECRETA_MUY_LARGA_PARA_LOCAL

# Email (Necesario para registro. Usar App Password de Gmail)
spring.mail.username=tu-email@gmail.com
spring.mail.password=tu-app-password
```

### 4.3. Compilación y Ejecución

Dentro de la carpeta raíz del backend, ejecute:

```bash
# Limpiar y empaquetar el proyecto (saltando tests para agilizar)
./mvnw clean package -DskipTests
# En Windows usar: mvnw.cmd clean package -DskipTests

# Ejecutar el jar generado
java -jar target/reacciona-0.0.1-SNAPSHOT.jar
```

* **Verificación:** Abra su navegador en http://localhost:8080/swagger-ui.html. Debería ver la documentación de la API.


## 5. Instalación del Frontend (Web) 💻

El frontend utiliza Next.js 15 con React 19 y Tailwind CSS.

### 5.1. Clonar el repositorio
```bash
git clone https://github.com/joseosvaldofc/reacciona.git
cd reacciona
git checkout develop
```

### 5.2. Instalación de Dependencias
Se recomienda usar pnpm ya que existe un archivo pnpm-lock.yaml, pero npm también funciona.

```bash
# Opción con npm
npm install --legacy-peer-deps

# Opción con pnpm (si lo tiene instalado)
pnpm install
```

### 5.3. Configuración de Entorno

Cree un archivo llamado .env.local en la raíz del proyecto frontend para apuntar al backend local:
```Fragmento de código
NEXT_PUBLIC_API_URL=http://localhost:8080
```
### 5.4. Construcción y Ejecución (Modo Producción)

Para simular el entorno real, generaremos la build optimizada en lugar de usar el modo dev.
```Bash

# Construir la aplicación
npm run build

# Iniciar el servidor de producción local
npm start
```

* **Verificación:** Abra su navegador en http://localhost:3000. Debería ver la pantalla de inicio de Reacciona.

##  6. Datos de Acceso Iniciales 🔐

Una vez levantado el sistema, siga estos pasos para configurar el acceso inicial::

1. Vaya a [http://localhost:3000/register](http://localhost:3000/register) y **cree un usuario nuevo**.
2. El rol por defecto para este nuevo usuario será `Estudiante`.
3. **Para crear un Administrador** por primera vez (proceso de _Bootstraping_), deberá modificar el rol directamente en la base de datos:


```SQL
-- Ejecutar en su cliente SQL
UPDATE usuarios SET rol = 'ADMIN' WHERE email = 'su-email-registrado@ejemplo.com';
```
4. Ahora inicie sesión con ese usuario para acceder al Panel de Administración.

## 7. Solución de Problemas Comunes (Troubleshooting) 🛠️

| Problema / Error | Causa Posible | Solución Sugerida |
| :--- | :--- | :--- |
| **"Port 8080 was already in use"** | Otro servicio está usando el puerto del backend. | Cambie `server.port=8081` en el archivo `application.properties` del backend. |
| **"Connection refused" al conectar a la BD** | PostgreSQL no está corriendo o las credenciales son incorrectas. | Verifique que el servicio de Postgres esté **activo** (en Servicios de Windows/Linux) y que el puerto sea el 5432 (o el configurado). |
| **Fallo al enviar correos** | La contraseña de Gmail no es válida o no es una "App Password". | Genere una **contraseña de aplicación** en la configuración de seguridad de su cuenta de Google. |