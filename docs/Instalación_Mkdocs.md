# Memoria Técnica: Documentación Web con MkDocs

Aquí explico cómo he montado la web de la **Guía básica de las claves SSH** (hecha por Jhon_David) usando **MkDocs** y la plantilla **Material for MkDocs**.

## 1. Instalación y puesta en marcha desde el CMD

Antes de ponerme a escribir las páginas, instalé todo lo necesario desde la consola de Windows (`cmd`). Como MkDocs funciona con Python, primero bajé el programa principal, el tema Material y el plugin de idiomas usando `pip`:

```bash
pip install mkdocs mkdocs-material mkdocs-static-i18n
```

![Error al cargar imagen](img/cmd.png)

Cuando terminó de instalarse, creé la estructura del proyecto ejecutando `mkdocs new .` dentro de mi carpeta (`D:\2º ASIR\mi-mkdocs`). Eso me generó solo el archivo `mkdocs.yml` y la carpeta `docs/`.

Mientras iba haciendo la web, usé este comando para ir viendo los cambios en mi ordenador:

```bash
mkdocs serve
```

![Error al cargar imagen](img/cmd2.png)

Esto abre una web local en `http://127.0.0.1:8000` que se actualiza sola; cada vez que guardaba un archivo `.md` o cambiaba algo en la configuración, la página se recargaba al momento en el navegador. Y cuando ya está todo terminado, si ejecutas `mkdocs build`, te crea la carpeta `site/` con todos los HTML listos para subirlos a cualquier servidor.

## 2. Cómo está organizado el proyecto

Para no liarme, he dejado toda la configuración general en el archivo `mkdocs.yml` y los textos de cada página dentro de la carpeta `docs/`.

En `mkdocs.yml` es donde pongo el título de la web, los colores, los plugins, las extensiones y el orden del menú. Dentro de `docs/` van las páginas en sí. Como quería que la web estuviera en español y en inglés sin tener que duplicar carpetas, les puse un sufijo al final del nombre (`archivo.md` para español y `archivo.en.md` para inglés):

- En `index.md` (y `index.en.md`) está la portada con los objetivos y las herramientas.
- La teoría sobre qué es SSH y cómo van `ssh-keygen` y `ssh-agent` está en `introducion.md`.
- Todos los pasos prácticos —instalar el servidor, crear las claves, pasarlas y poner bien los permisos— van en `instalacion.md`.
- En `funcionamiento.md` cuento cómo comprobar que entra sin contraseña, cómo desactivar el acceso con clave normal y cómo usar el agente SSH.
- Los fallos típicos que suelen dar guerra los he juntado en `Errores_comunes.md`, y el final del trabajo está en `Conclusiones.md`.

Todas las capturas (`status-server.png`, `ssh-clave.png`, `clave-privada.png`, `Error.png`, `Error2.png` y `solucion.png`) las he metido en `docs/img/` para enlazarlas fácil desde cada página.

## 3. Diseño y navegación

Para que la web quede limpia y sea fácil de leer, he puesto el tema **Material for MkDocs** (`name: material`) con el español (`language: es`) como idioma por defecto.

Arriba en la barra hay un botón para cambiar entre dos colores: el modo claro (`scheme: default` en azul con el icono `material/brightness-7`) y el modo oscuro (`scheme: slate` en gris azulado con el icono `material/brightness-4`). Para moverse por la web, quité las pestañas de arriba y dejé el menú fijo a la izquierda. Así tienes todos los temas a la vista y, a la derecha, te va saliendo un índice con los subapartados (`##` y `###`) de la página en la que estés.

También activé dos cosas en `features` que vienen muy bien: `content.code.copy`, que pone un botón para copiar los comandos con un clic, y `navigation.footer`, que añade botones abajo del todo para ir pasando de página en página sin tener que subir arriba.

## 4. Plugins que he usado

En `mkdocs.yml` solo he metido dos plugins. El primero es `search`, que ya viene puesto y sirve para buscar palabras o comandos en la web desde la barra de arriba. El segundo es `i18n` (`mkdocs-static-i18n`), configurado con `docs_structure: suffix` para español (`es`) e inglés (`en`). Este es el que pone el botón para cambiar de idioma, junta cada `.md` con su `.en.md` y traduce los títulos del menú gracias a `nav_translations` (pasando *Inicio* a *Home*, *Instalacion* a *Installation*, etc.).

## 5. Extensiones de Markdown

Para darle un poco más de vida al texto, activé tres extensiones en `markdown_extensions`:

- Con `admonition` puedo poner cajas de aviso con colores e iconos (`!!! info`, `!!! note`, `!!! failure` y `!!! success`).
- Con `pymdownx.details` esas cajas se pueden abrir y cerrar si hace falta.
- Con `pymdownx.superfences` evito que se descuadre la página cuando meto bloques de código (` ```bash `) dentro de listas numeradas o dentro de una caja de aviso.

## 6. Cómo he dado formato a las páginas

En cada página he ido combinando varias cosas de Markdown para que los comandos se diferencien bien de las explicaciones. Todos los comandos de terminal (`apt`, `systemctl`, `ssh-keygen`, `ssh-copy-id`, `chmod`, `sshd`) y los trozos del archivo `/etc/ssh/sshd_config` van dentro de bloques ` ```bash `, mientras que para rutas sueltas (`~/.ssh/authorized_keys`), permisos (`700`, `600`) o ajustes (`PubkeyAuthentication yes`) dentro de una frase uso comillas invertidas.

Para datos como los requisitos previos o la tabla de permisos he usado tablas alineadas a la izquierda (`:---`). En la portada metí una caja `!!! info` con los datos del trabajo, y en la parte de errores comunes usé bloques `!!! failure` en rojo y `!!! success` en verde para ver rápido qué falla y qué comando lo arregla. Todo está separado por títulos (`#`, `##`, `###`) y líneas (`---`) que van montando el índice de la derecha.