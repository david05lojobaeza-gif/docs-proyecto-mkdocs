# Conclusión

Con este proyecto hemos logrado configurar un acceso remoto seguro a servidores Ubuntu sustituyendo las contraseñas tradicionales por claves SSH 

## ¿Qué hemos conseguido?

- **Más seguridad:** Al desactivar el acceso por contraseña y usar claves públicas y privadas, bloqueamos los ataques de fuerza bruta y evitamos que nos roben las credenciales por la red.
- **Claves rápidas y fiables:** Hemos aprendido a usar  el algoritmo **Ed25519** por ser el más moderno y rápido, dejando **RSA** solo para equipos antiguos.
- **Archivos bien protegidos:** Aplicando los permisos adecuados y una passphrase nos aseguramos de que nadie más en el equipo pueda leer ni copiar nuestra clave privada 
- **Comodidad al trabajar:** Gracias al agente SSH, solo tenemos que escribir la frase de paso una vez por sesión y no en cada conexión.

## Mejoras futuras 

Estan son una serie de propuestas para futuras mejoras del proyecto:

- **Renovar las claves cada cierto tiempo:** Cambiar las claves una vez al año y borrar de los servidores las que ya no se usen. 
- **Bloquear intentos sospechosos:** Instalar herramientas para bloquear automáticamente las direcciones IP que intenten atacar el servidor. 
- **Acceso centralizado:** Usar certificados SSH en lugar de copiar las claves a mano en cada servidor cuando la red tenga muchos equipos. 
