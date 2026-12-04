# Instalación y Configuración de SSH

A continuación se detallan los pasos para la instalación del servicio SSH y la configuración de la autenticación mediantes claves de Ubuntu Server

## Requisitos Previos

| Componente / Elemento | Equipo | Requisito / Detalle |
| :--- | :--- | :--- |
| **Terminal local** | Cliente | Acceso a una terminal en el equipo cliente con sistema operativo Ubuntu. |
| **Cliente OpenSSH** | Cliente | Instalado en el equipo origen (incluido por defecto en Ubuntu; verificable mediante `ssh -V`). |
| **Servicio servidor OpenSSH** | Servidor | Paquete `openssh-server` activo y accesible por red en el equipo destino. |
| **Credenciales de acceso** | Servidor | Usuario y contraseña válidos de acceso inicial en el servidor remoto para realizar la primera transferencia de la clave pública. |

## 1. Instalar y activar el servicio SSH

Lo primero que debemos hacer es instalar el servicio SSH para ello deberemos instalar el paquete **Openssh-server** para permitir las conexiones remotas seguras en la máquina servidor. 

```bash
sudo apt install openssh-server -y 
```
A continuación, habilitamos el servicio para que arranque automáticamente y comprobamos que se encuentra activo.

```bash
sudo systemctl enable --now ssh 
```

![Error al cargar la imagen](img/status-server.png)


---

## 2. Generación del par de claves en el equipo cliente

El proceso comienza creando un par de claves (privada y pública) en la máquina desde la que se iniciará la conexión. Vamos a usar el algoritmo **Ed 25519** es recomendable ya que ofrece mayor seguridad criptográfica y tiene un rendimiento superior frente a RSA.

### 2.1 Creación de clave Ed 25519 

Ejecute el siguiente comando en la terminal del equipo cliente 

```bash
ssh-keygen -t ed25519 -C "usuario@dominio.local"
```

Ejemplo:

![Error al cargar la imagen](img/ssh-clave.png)

---

### 2.2 Creación de clave RSA

También explicaremos cómo crear claves con algoritmo RSA en caso de conectar con servidores que no soporten Ed 25519.

```bash
ssh-keygen -t rsa -b 4096 -C "usuario@dominio.local"
```

![Error al cargar la imagen](img/clave-privada.png)

## 3. Instalación de la clave pública en el Servidor Remoto

Para autorizar el acceso, el contenido de la clave pública debe incorporarse al archivo **~/.ssh/authorized_keys** del usuario correspondiente en el servidor destino.

### 3.1 Método automatizado

Usamos ssh-copy-id que transfiere la clave pública y ajusta automáticamente los permisos requeridos en el servidor remoto.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub usuario@direccion_ip_servidor
```

### 3.2 Método manual

En caso de que no se pueda usar ssh-copy-id por cualquier motivo, copie la clave pública mediante canal cifrado creando el directorio y asignando permisos estrictos en una sola instrucción

```bash
cat ~/.ssh/id_ed25519.pub | ssh usuario@direccion_ip_servidor "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

## 4. Verificación y Endurecimiento de Permisos

El demonio SSH ( sshd ) rechaza por seguridad cualquier clave cuyos archivos o directorios
contenedores posean permisos de escritura para otros usuarios del sistema.

Verifique que se cumpla la matriz de permisos siguiente tanto en cliente como en servidor:

| Ruta / Archivo | Permisos | Comando | Función |
| :--- | :--- | :--- | :--- |
| `~/.ssh/` | `700 (drwx------)` | `chmod 700 ~/.ssh` | Directorio contenedor de configuración y claves SSH. |
| `~/.ssh/id_ed25519` | `600 (-rw-------)` | `chmod 600 ~/.ssh/id_ed25519` | Clave privada del cliente. Lectura/escritura solo propietario. |
| `~/.ssh/id_ed25519.pub` | `644 (-rw-r--r--)` | `chmod 644 ~/.ssh/id_ed25519.pub` | Clave pública distribuible a servidores remotos. |
| `~/.ssh/authorized_keys` | `600 (-rw-------)` | `chmod 600 ~/.ssh/authorized_keys` | Lista de claves públicas autorizadas en el servidor destino. |