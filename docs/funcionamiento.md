## 1. Validación de Acceso y Endurecimiento del Servicio SSH

Comprobar el funcionamiento iniciando sesión desde el equipo cliente

```bash
ssh -i ~/.ssh/id_ed25519 usuario@direccion_ip_servidor
```
## 2. Deshabilitación de autenticación por contraseña

Una vez verificado que el acceso por clave funciona correctamente, se recomienda desactivar el inicio de sesión mediante contraseña en el servidor remoto editando el archivo /etc/ssh/sshd_config

```bash
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin prohibit-password
```

Aplica los cambios y reiniciar el servicio

```bash
sudo sshd -t && sudo systemctl restart ssh
```

### Gestión de Agente SSH 

Para evitar introducir la frase de paso en cada conexión durante una misma sesión de trabajo cargue la clave en el agente de memoria del sistema.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
