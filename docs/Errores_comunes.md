## Errores comunes

## Clave privada con permisos demasiado abiertos
!!! failure "Error"
    
    El cliente SSH detecta que otros usuarios del sistema local tienen permisos de lectura sobre la clave privada y la ignora por seguridad.

!!! success "Solución"
    Restringir los permisos de la clave privada para que únicamente su propietario pueda leerla y escribirla:

    ```bash
    chmod 600 ~/.ssh/id_ed25519
    ```
Asi se veria
![Error al cargar la imagen](img/Error.png)

## Acceso denegado por clave pública 

Se veria asi el error:
![Error al cargar la imagen](img/Error2.png)

!!! failure "Error"

El servidor remoto rechaza la clave porque los permisos del directorio ~/.ssh/ o del archivo authorized_keys en el destino son incorrectos, la clave pública no se copió completa, o la autenticación por clave no está habilitada en sshd_config 

!!! success "Solución"
    1. Verificar en el servidor remoto que se cumple la matriz estricta de permisos:

        ```bash
        chmod 700 ~/.ssh
        chmod 600 ~/.ssh/authorized_keys
        ```

    2. Comprobar que `/etc/ssh/sshd_config` contiene la directiva `PubkeyAuthentication yes`.

    3. Forzar la ruta exacta de la clave al conectar desde el cliente:

        ```bash
        ssh -i ~/.ssh/id_ed25519 usuario@direccion_ip_servidor
        ```

## Cambio en la huella digital del servidor remoto 

!!! failure "Error"

El servidor destino ha sido reinstalado, clonado o su dirección IP ha sido reasignada a otra máquina, por lo que su clave pública de host no coincide con la almacenada en ~/.ssh/known_hosts. 

!!! success "Solución"
    Eliminar el registro antiguo asociado a la IP del servidor y volver a aceptar la nueva huella digital:

    ```bash
    ssh-keygen -R direccion_ip_servidor
    ```

![Error al cargar la imagen](img/solucion.png)
