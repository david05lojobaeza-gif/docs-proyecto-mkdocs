# Inicio

Bienvenido a la documentación técnica de nuestro trabajo de Servicios de red e internet 

## Objetivos

Este proyecto tiene como objetivo documentar el procedimiento para generar, instalar, verificar y proteger pares de claves criptográficas SSH en entornos Linux Ubuntu. 

- **Generación del par de claves:** Creación de claves asimétricas mediante los algoritmos Ed25519 (estándar recomendado) y RSA-4096 (compatibilidad con sistemas heredados), protegidas mediante frase de paso (passphrase).
- **Despliegue y matriz de permisos:** Transferencia segura de la clave pública al servidor remoto (ssh-copy-id y método manual) y aplicación de permisos restrictivos (chmod) en cliente y servidor.
- **Hardening y optimización:** Desactivación del inicio de sesión por contraseña en el servicio OpenSSH y gestión de sesiones mediante el agente en memoria (ssh-agent).

## Estructura de la documentación

- **Introducción:** Fundamentos de la criptografía asimétrica aplicada a SSH y mitigación de riesgos frente a contraseñas tradicionales.
- **Instalación y Requisitos:** Verificación del entorno OpenSSH y pasos detallados para generar las claves en el equipo cliente.
- **Uso y Funcionamiento:** Guía para instalar la clave en el servidor remoto, configurar permisos, usar el agente SSH y endurecer sshd_config.
- **Errores Comunes:** Diagnóstico y solución rápida a los fallos habituales de permisos, huellas de host y conexiones rechazadas.
- **Conclusiones:** Resumen de las mejoras de seguridad obtenidas y posibles ampliaciones futuras.

## Tecnologías usadas

| Tecnología | Descripción |
| :--- | :--- |
| **OpenSSH** | Herramienta de conectividad segura mediante protocolo SSH. |
| **Ed25519** | Algoritmo de firma digital basado en curvas elípticas. |
| **RSA-4096** | Algoritmo criptográfico asimétrico utilizado para compatibilidad con sistemas heredados. |
| `ssh-copy-id` | Utilidad automatizada para instalar claves públicas en servidores remotos con permisos adecuados. |
| `ssh-agent` | Gestor en memoria que almacena claves privadas desbloqueadas durante la sesión de trabajo. |
