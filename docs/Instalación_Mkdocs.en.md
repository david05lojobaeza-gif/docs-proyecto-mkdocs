# Technical Report: Web Documentation with MkDocs

Here I explain how I built the **Basic Guide to SSH Keys** website (created by Jhon_David) using **MkDocs** and the **Material for MkDocs** theme.

## 1. Installation and Setup from CMD

Before writing any pages, I installed everything I needed from the Windows command prompt (`cmd`). Since MkDocs runs on Python, I first downloaded the main tool, the Material theme, and the language plugin using `pip`:

```bash
pip install mkdocs mkdocs-material mkdocs-static-i18n
```

![Error loading image](img/cmd.png)

Once the installation finished, I set up the project structure by running `mkdocs new .` inside my folder (`D:\2º ASIR\mi-mkdocs`). That automatically created the `mkdocs.yml` file and the `docs/` folder for me.

While building the site, I used this command to preview the changes on my computer:

```bash
mkdocs serve
```

![Error loading image](img/cmd2.png)

This opens a local website at `http://127.0.0.1:8000` that updates automatically; every time I saved a `.md` file or changed something in the configuration, the page reloaded right away in the browser. And once everything is done, running `mkdocs build` generates the `site/` folder with all the HTML files ready to upload to any web server.

## 2. How the Project is Organized

To keep things simple, I placed all the general settings in the `mkdocs.yml` file and the text for each page inside the `docs/` folder.

In `mkdocs.yml` is where I set the site title, colors, plugins, extensions, and menu order. Inside `docs/` are the actual pages. Since I wanted the website in both Spanish and English without duplicating folders, I added a suffix to the end of each filename (`file.md` for Spanish and `file.en.md` for English):

- `index.md` (and `index.en.md`) holds the home page with the goals and tools.
- The theory behind what SSH is and how `ssh-keygen` and `ssh-agent` work is in `introducion.md`.
- All the practical steps—installing the server, creating keys, copying them over, and setting permissions—go in `instalacion.md`.
- In `funcionamiento.md`, I explain how to test passwordless login, disable standard password access, and use the SSH agent.
- Common errors that usually give trouble are grouped together in `Errores_comunes.md`, and the wrap-up of the project is in `Conclusiones.md`.

All the screenshots (`status-server.png`, `ssh-clave.png`, `clave-privada.png`, `Error.png`, `Error2.png`, `solucion.png`, `cmd.png`, and `cmd2.png`) are stored in `docs/img/` so I can easily link them from each page.

## 3. Design and Navigation

To make the site look clean and easy to read, I used the **Material for MkDocs** theme (`name: material`) with Spanish (`language: es`) as the default language.

In the top bar, there is a button to switch between two color modes: light mode (`scheme: default` in blue with the `material/brightness-7` icon) and dark mode (`scheme: slate` in blue-grey with the `material/brightness-4` icon). To move around the site, I removed the top tabs and kept a fixed menu on the left. That way, all sections stay visible, and on the right, an automatic table of contents shows the subsections (`##` and `###`) of whatever page you are reading.

I also turned on two really useful options under `features`: `content.code.copy`, which adds a button to copy commands with a single click, and `navigation.footer`, which puts buttons at the very bottom to move from one page to the next without scrolling back up.

## 4. Plugins I Used

In `mkdocs.yml`, I only added two plugins. The first one is `search`, which comes built-in and lets you look up words or commands across the site from the top bar. The second one is `i18n` (`mkdocs-static-i18n`), configured with `docs_structure: suffix` for Spanish (`es`) and English (`en`). This is what adds the language switcher button, pairs every `.md` file with its `.en.md` version, and translates the menu titles using `nav_translations` (turning *Inicio* into *Home*, *Instalacion* into *Installation*, etc.).

## 5. Markdown Extensions

To give the text a bit more life, I enabled three extensions under `markdown_extensions`:

- With `admonition`, I can add callout boxes with custom colors and icons (`!!! info`, `!!! note`, `!!! failure`, and `!!! success`).
- With `pymdownx.details`, those boxes can be expanded and collapsed if needed.
- With `pymdownx.superfences`, I prevent the page layout from breaking when I place code blocks (` ```bash `) inside numbered lists or inside a callout box.

## 6. How I Formatted the Pages

On every page, I combined several Markdown elements so commands stand out clearly from the explanations. All terminal commands (`apt`, `systemctl`, `ssh-keygen`, `ssh-copy-id`, `chmod`, `sshd`) and snippets from `/etc/ssh/sshd_config` go inside ` ```bash ` blocks, while standalone paths (`~/.ssh/authorized_keys`), permissions (`700`, `600`), or settings (`PubkeyAuthentication yes`) inside a sentence use inline code with backticks.

For structured data like prerequisites or the permission matrix, I used left-aligned tables (`:---`). On the home page, I placed an `!!! info` box with the project details, and in the common errors section, I used red `!!! failure` and green `!!! success` boxes so you can quickly spot what went wrong and which command fixes it. Everything is divided by headings (`#`, `##`, `###`) and horizontal lines (`---`) that automatically build the right-hand index.