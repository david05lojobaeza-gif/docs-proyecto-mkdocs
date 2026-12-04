En este proyecto trabajaremos con los mecanismos fundamentales de seguridad y acceso remoto que permiten administrar servidores y repositorios de forma cifrada, segura y sin depender de contraseñas tradicionales 

## Protocolo SSH

El protocolo **SSH** (Secure Shell) es un estándar de red que permite establecer conexiones remotas seguras sobre canales inseguros mediante el uso de las siguientes piezas clave:

- **Clave Pública:** Es el archivo que se comparte y se aloja en el servidor o servicio remoto (como GitHub o una máquina Linux) para identificar al usuario.

- **Clave Privada:**  Es el archivo secreto que permanece únicamente en el equipo del cliente y nunca debe compartirse.

## Herramientas de Gestión (ssh-keygen y ssh-agent)

**OpenSSH** (ssh-keygen) nos permite generar, gestionar y convertir pares de claves de autenticación utilizando algoritmos modernos como Ed25519 o RSA. Esto facilita la creación de credenciales únicas para cada dispositivo o entorno de trabajo.

**ssh Agent** (ssh-agent) es un programa en segundo plano que mantiene las claves privadas descifradas en memoria durante la sesión. Permite conectarse a múltiples servidores o realizar operaciones con Git de forma fluida sin necesidad de escribir la passphrase en cada conexión.

## Generación de claves SSH

Ejecuta los siguientes comandos en tu terminal para crear el par de claves:

```bash
ssh-keygen -t ed25519 -C "tu_correo@ejemplo.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```