# Pets Workshop

*Read this in other languages: [English](./README.md)*

> Esta es una traducción al español del [README original](./README.md).

Sitio web de un refugio de perros ficticio, usado como proyecto base para talleres guiados de GitHub (incluyendo GitHub Copilot), dirigido a desarrolladores y estudiantes que quieren aprender flujos de trabajo de GitHub sobre una aplicación full-stack real.

![demo](ruta-a-gif-o-screenshot.gif)
<!-- COMPLETAR: no se encontró ningún GIF ni captura de pantalla en el repositorio. Agrega una imagen o grabación corta que muestre el listado de perros y el detalle de un perro. -->

## Problema / Motivación

Este repositorio contiene el proyecto para dos talleres guiados que exploran distintas funcionalidades de GitHub: uno de [una hora](./content/1-hour/README.md) enfocado en GitHub Copilot, y otro de [día completo](./content/full-day/README.md) que cubre un flujo típico de DevOps con GitHub. En ambos, el participante actúa como voluntario que ayuda a un refugio de perros ficticio a construir su sitio web.

## Demo

<!-- COMPLETAR: no se encontró una URL de despliegue público ni referencia a un ambiente en vivo (no hay docker-compose.yml, vercel.json, netlify.toml, Procfile ni workflow de CI/CD para deploy en .github/). Agrega el link si el proyecto tiene una instancia desplegada, o confirma que solo se ejecuta localmente. -->

## Stack técnico

- **Frontend:** [Astro](https://astro.build/) 5 (modo `server`) con [Svelte](https://svelte.dev/) 5 para componentes dinámicos, [Tailwind CSS](https://tailwindcss.com/) 4 y TypeScript.
- **Backend:** [Flask](https://flask.palletsprojects.com/) con [SQLAlchemy](https://www.sqlalchemy.org/) (`flask_sqlalchemy`) y `flask-cors`.
- **Base de datos:** SQLite (`server/dogshelter.db`), con script de carga inicial en [`server/utils/seed_database.py`](./server/utils/seed_database.py).
- **Infraestructura/Deploy:** `Dockerfile` en [`client/`](./client/Dockerfile) (Node LTS, build de Astro con adaptador `@astrojs/node` en modo `standalone`, expone el puerto 4321). No hay Dockerfile ni configuración de despliegue para el backend. Dependabot está configurado para actualizar dependencias npm de `client/` semanalmente ([`.github/dependabot.yml`](./.github/dependabot.yml)).

## Características principales

- Listado de perros disponibles vía API (`GET /api/dogs`) y en la página principal.
- Página de detalle por perro (`GET /api/dogs/<id>`) con raza, edad, género, descripción y estado de adopción (`Available`, `Adopted`, `Pending`).
- Página "About" (`client/src/pages/about.astro`).
- Validaciones de modelo en el backend (longitud de nombre/descripción, valores permitidos de género) definidas en [`server/models/dog.py`](./server/models/dog.py).
- Pruebas unitarias del backend con `pytest` y pruebas end-to-end del frontend con Playwright.
- Scripts de arranque automatizado (`scripts/start-app.sh` / `scripts/start-app.ps1`) que crean el entorno virtual, instalan dependencias y levantan ambos servidores.

## Cómo correrlo localmente

### Requisitos previos

- [Python 3](https://www.python.org/) (con `pip`)
- [Node.js](https://nodejs.org/) (con `npm`)

### Inicio rápido (recomendado)

```powershell
# Windows (PowerShell)
./scripts/start-app.ps1
```

```sh
# macOS/Linux (o Git Bash en Windows)
./scripts/start-app.sh
```

Una vez en ejecución:

- Backend (Flask API): [http://localhost:5100](http://localhost:5100) (por ejemplo, `http://localhost:5100/api/dogs`).
- Frontend (Astro/Svelte): [http://localhost:4321](http://localhost:4321).

`Ctrl+C` detiene ambos servidores.

> [!NOTE]
> El backend solo expone rutas de API — no hay página en la raíz `http://localhost:5100`, así que abrirla directamente da `404 Not Found`. Es el comportamiento esperado; usa un endpoint como `/api/dogs` o `/api/dogs/1`. Para navegar el sitio, entra a `http://localhost:4321`.
>
> [!NOTE]
> Los scripts crean y activan automáticamente un entorno virtual (`venv/`). Si PowerShell bloquea `Activate.ps1` por su política de ejecución:
>
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ./venv/Scripts/Activate.ps1
> ```

### Ejecución manual

**Backend (API Flask):**

```sh
cd server
python -m venv ../venv        # solo la primera vez
source ../venv/bin/activate   # en Windows: ../venv/Scripts/activate
pip install -r requirements.txt
python app.py
```

API en [http://localhost:5100](http://localhost:5100).

**Frontend (Astro/Svelte):**

```sh
cd client
npm install
npm run dev
```

Sitio en [http://localhost:4321](http://localhost:4321).

### Variables de entorno

No se encontró ningún archivo `.env.example` ni referencias a `os.environ`/`process.env` en el código: el proyecto no requiere variables de entorno para correr en local.

### Ejecución de pruebas

- Backend: `cd server && python -m pytest`
- Frontend (end-to-end): `cd client && npm run test:e2e`

## Decisiones técnicas relevantes

<!-- COMPLETAR: por qué se eligió Astro + Svelte sobre otros frameworks de frontend, por qué Flask sobre otros frameworks de backend (p. ej. FastAPI, Django), y qué trade-offs se consideraron. Esta información solo la tiene quien diseñó el proyecto. -->

## Estado del proyecto

<!-- COMPLETAR: el historial de git muestra actividad reciente (último commit "Actualización de README", 2026-08-14), pero la clasificación real (Activo / Mantenido / Archivado) depende de la intención del mantenedor, no del código. -->

## Autor / Rol

<!-- COMPLETAR: el archivo .github/CODEOWNERS lista como mantenedores del proyecto original a @geektrainer, @peckjon y @chrisreddington. Si este repositorio es un fork o una traducción, agrega aquí tu nombre y tu rol específico (p. ej. traducción al español). -->

## Licencia

MIT — ver el archivo [LICENSE](./LICENSE) para los términos completos.
