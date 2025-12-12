**Proyecto:** Reacciona

**Arquitectura:** Microservicios en EC2 con Balanceo de Carga (ALB)

---

## 1. Arquitectura del Sistema

El despliegue consta de dos servidores (EC2) aislados por capas de seguridad, accesibles únicamente a través de Balanceadores de Carga de Aplicación (ALB).

* **Frontend:** Next.js + Nginx (Reverse Proxy) -> Expuesto vía ALB Público.
* **Backend:** Java Spring Boot -> Expuesto vía ALB Público (API Gateway).
* **Base de Datos:** Amazon RDS (PostgreSQL).

---

## 2. Despliegue del Backend (API) ☕

### 2.1. Preparación de la Instancia EC2

1.  **Lanzar Instancia:** Ubuntu Server 22.04 LTS (t3.micro o superior).
2.  **Configurar Seguridad Inicial:** Permitir SSH (22) y HTTP (80/8080) desde `0.0.0.0/0`.
3.  **Instalar Java (JDK 17):**
    ```bash
    sudo apt update && sudo apt upgrade -y
    sudo apt install openjdk-17-jdk -y
    java --version # Verificar instalación
    ```

### 2.2. Instalación del Artefacto (.jar)

1.  **Generar Build (Localmente):** Ejecutar `mvn clean package` en el proyecto backend.
2.  **Transferir Archivo:** Usar SCP para subir el `.jar` al servidor.
    ```powershell
    scp -i "tu-llave.pem" target/reacciona-0.0.1-SNAPSHOT.jar ubuntu@IP-PUBLICA-BACKEND:~/app.jar
    ```

### 2.3. Configuración del Servicio (Systemd)

Para que el backend corra en el puerto 80 y se reinicie automáticamente.

1.  **Crear archivo de servicio:**
    ```bash
    sudo nano /etc/systemd/system/reacciona.service
    ```
2.  **Pegar la siguiente configuración** (Asegurando `User=root` para usar puerto 80):

    ```ini
    [Unit]
    Description=Reacciona Backend Service
    After=network.target

    [Service]
    User=root
    WorkingDirectory=/home/ubuntu
    # Se inyectan las variables y el CORS directamente en el comando de inicio
    ExecStart=/usr/bin/java -Dapp.cors.allowed-origins=http://localhost:3000,http://DNS-DEL-ALB-FRONTEND -jar /home/ubuntu/app.jar --spring.profiles.active=test
    SuccessExitStatus=143
    Restart=on-failure
    RestartSec=10

    # Variables de Entorno (Credenciales de Producción)
    Environment="DB_HOST=db-reacciona.cblljnwk6y7n.us-east-1.rds.amazonaws.com"
    Environment="DB_PORT=5432"
    Environment="DB_NAME=postgres"
    Environment="DB_USER=postgres"
    Environment="DB_PASS=TU_PASSWORD_DB"
    Environment="SECRET_KEY=TU_SECRET_KEY_JWT"
    Environment="MAIL_USER=reacciona.backend@gmail.com"
    Environment="MAIL_PASS=TU_PASSWORD_APP_GOOGLE"

    [Install]
    WantedBy=multi-user.target
    ```
    > **Nota:** Reemplazar `DNS-DEL-ALB-FRONTEND` con el DNS real una vez creado el balanceador del paso 4. Ver propiedad `app.cors.allowed-origins` en.

3.  **Iniciar Servicio:**
    ```bash
    sudo systemctl enable reacciona.service
    sudo systemctl start reacciona.service
    ```

---

## 3. Despliegue del Frontend (Web) 💻

### 3.1. Preparación de la Instancia EC2

1.  **Lanzar Instancia:** Ubuntu Server 22.04 LTS.
2.  **Configurar Swap (Memoria Virtual):** Necesario para compilar Next.js en capa gratuita.
    ```bash
    sudo fallocate -l 2G /swapfile
    sudo chmod 600 /swapfile
    sudo mkswap /swapfile
    sudo swapon /swapfile
    echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
    ```
3.  **Instalar Entorno (Node, Nginx, PM2):**
    ```bash
    # Instalar Node.js LTS
    curl -o- [https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh](https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh) | bash
    source ~/.bashrc
    nvm install --lts

    # Instalar herramientas globales
    npm install -g pnpm pm2

    # Instalar Servidor Web
    sudo apt install nginx -y
    ```

### 3.2. Despliegue del Código

1.  **Clonar y Compilar:**
    ```bash
    git clone [https://github.com/JoseOsvaldoFC/reacciona.git](https://github.com/JoseOsvaldoFC/reacciona.git)
    cd reacciona
    git switch develop
    pnpm install

    # Crear variables de entorno TEMPORALES (luego se actualizarán con el ALB)
    nano .env.local 
    # Contenido: NEXT_PUBLIC_API_BASE_URL=http://IP-PUBLICA-BACKEND

    pnpm run build
    ```
2.  **Iniciar con PM2:**
    ```bash
    pm2 start pnpm --name "frontend" -- run start
    pm2 save
    pm2 startup
    # (Ejecutar el comando que arroje pm2 startup)
    ```
3.  **Configurar Nginx (Reverse Proxy):**
    Editar `/etc/nginx/sites-available/frontend` para redirigir tráfico del puerto 80 al 3000.
    ```nginx
    server {
        listen 80;
        location / {
            proxy_pass http://localhost:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
    }
    ```
4.  **Activar sitio y reiniciar Nginx:**
    ```bash
    sudo ln -s /etc/nginx/sites-available/frontend /etc/nginx/sites-enabled/
    sudo systemctl restart nginx
    ```

---

## 4. Configuración de Balanceadores de Carga (AWS ALB) ⚖️

Para un entorno de producción seguro, no accedemos a las IPs directas, sino a través de balanceadores.

### 4.1. ALB Backend (API)

* **Target Group:** Crear grupo `tg-backend`. Tipo: Instance. Puerto: 80 (Ya que nuestro backend corre en 80 con root). Health Check: `/`.
* **Load Balancer:** Crear ALB `alb-backend`. Scheme: Internet-facing.
* **Security Group (ALB Backend):**
    * **Regla Crítica:** Permitir tráfico HTTP (80) desde *Anywhere* (0.0.0.0/0).
    * *Razón: El frontend corre en el navegador del cliente, por lo que la petición viene de internet, no del servidor frontend.*

### 4.2. ALB Frontend (Web)

* **Target Group:** Crear grupo `tg-frontend`. Tipo: Instance. Puerto: 80 (Nginx escucha aquí).
* **Load Balancer:** Crear ALB `alb-frontend`. Scheme: Internet-facing.
* **Security Group (ALB Frontend):** Permitir tráfico HTTP (80) desde *Anywhere* (0.0.0.0/0).

---

## 5. Conexión y Cierre de Seguridad (Paso Final) 🔒

Ahora que tenemos los DNS de los balanceadores, actualizamos las aplicaciones para que "hablen" entre ellas a través de la infraestructura AWS y cerramos el acceso directo.

### 5.1. Actualizar Frontend (Variables de Entorno)

1.  Conectar por SSH al Frontend.
2.  Editar `.env.local`:
    ```bash
    NEXT_PUBLIC_API_BASE_URL=http://DNS-DEL-ALB-BACKEND
    ```
    *(Importante: Usar HTTP y sin puerto, el ALB escucha en el 80).*
3.  Reconstruir:
    ```bash
    pnpm run build
    pm2 restart frontend
    ```

### 5.2. Actualizar Backend (CORS)

1.  Conectar por SSH al Backend.
2.  Editar el servicio:
    ```bash
    sudo nano /etc/systemd/system/reacciona.service
    ```
3.  Actualizar la bandera de CORS en `ExecStart`:
    ```bash
    -Dapp.cors.allowed-origins=http://DNS-DEL-ALB-FRONTEND,https://DNS-DEL-ALB-FRONTEND
    ```
4.  Reiniciar:
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl restart reacciona
    ```

### 5.3. Hardening (Seguridad de Grupos)

Para evitar que se salten los balanceadores:

* **SG Instancia Backend:** Editar reglas de entrada. Borrar acceso `0.0.0.0/0` al puerto 80. Permitir puerto 80 **SOLO** desde el Security Group del ALB Backend.
* **SG Instancia Frontend:** Editar reglas de entrada. Borrar acceso `0.0.0.0/0` al puerto 80. Permitir puerto 80 **SOLO** desde el Security Group del ALB Frontend.

### ✅ Verificación Final

Acceder al navegador mediante `http://DNS-DEL-ALB-FRONTEND`. El sitio debe cargar y el Login debe funcionar, confirmando que la petición viaja:
**Usuario -> ALB Front -> EC2 Front -> Usuario -> ALB Back -> EC2 Back -> DB.**