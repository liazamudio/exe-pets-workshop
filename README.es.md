# Pets workshop

*Read this in other languages: [English](./README.md)*

> Esta es una traducción al español del [README original](./README.md).

Este repositorio contiene el proyecto para dos talleres guiados que exploran varias funcionalidades de GitHub. El proyecto es un sitio web para un refugio de perros ficticio, con un backend en [Flask](https://flask.palletsprojects.com/en/stable/) que utiliza [SQLAlchemy](https://www.sqlalchemy.org/), y un frontend en [Astro](https://astro.build/) que utiliza [Svelte](https://svelte.dev/) para las páginas dinámicas.

## Primeros pasos

> **[¡Comienza a aprender sobre desarrollo con GitHub!](./content/README.md)**

## Cómo ejecutar el proyecto

### Requisitos previos

- [Python 3](https://www.python.org/) (con `pip`)
- [Node.js](https://nodejs.org/) (con `npm`)

### Inicio rápido (recomendado)

Hay un script auxiliar que crea un entorno virtual de Python, instala las dependencias tanto del backend como del frontend, y arranca ambos servidores por ti.

- En macOS/Linux (o Git Bash en Windows):

  ```sh
  ./scripts/start-app.sh
  ```

- En Windows (PowerShell):

  ```powershell
  ./scripts/start-app.ps1
  ```

Una vez en ejecución:

- La API del backend (Flask) estará disponible en [http://localhost:5100](http://localhost:5100) (por ejemplo, [http://localhost:5100/api/dogs](http://localhost:5100/api/dogs)).
- El sitio del frontend (Astro/Svelte) estará disponible en [http://localhost:4321](http://localhost:4321).

Presiona `Ctrl+C` para detener ambos servidores.

> [!NOTE]
> El backend solo expone rutas de API — no existe una página en la raíz [http://localhost:5100](http://localhost:5100), así que abrirla directamente mostrará un `404 Not Found`. Esto es normal, no un error. Usa alguno de sus endpoints, por ejemplo [http://localhost:5100/api/dogs](http://localhost:5100/api/dogs) o [http://localhost:5100/api/dogs/1](http://localhost:5100/api/dogs/1). Para navegar el sitio como tal, entra a [http://localhost:4321](http://localhost:4321).
>
> [!NOTE]
> Los scripts crean y activan automáticamente un entorno virtual de Python (`venv/`). Si la activación no ocurre automáticamente (por ejemplo, si PowerShell bloquea `Activate.ps1` por su política de ejecución), actívalo tú mismo antes de instalar/ejecutar:
>
> ```powershell
> # PowerShell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass  # solo para esta sesión, si la activación está bloqueada
> ./venv/Scripts/Activate.ps1
> ```
>
> ```sh
> # bash / Git Bash
> source venv/Scripts/activate   # en macOS/Linux: source venv/bin/activate
> ```
>
> Tu terminal debería mostrar el prefijo `(venv)`. Para salir del entorno cuando termines, ejecuta `deactivate`.

### Ejecución manual

Si prefieres iniciar cada parte por separado:

#### Backend (API Flask)

```sh
cd server
python -m venv ../venv        # solo la primera vez
source ../venv/bin/activate   # en Windows: ../venv/Scripts/activate
pip install -r requirements.txt
python app.py
```

La API se ejecutará en [http://localhost:5100](http://localhost:5100).

#### Frontend (Astro/Svelte)

```sh
cd client
npm install
npm run dev
```

El sitio se ejecutará en [http://localhost:4321](http://localhost:4321).

### Ejecución de pruebas

- Pruebas del backend: `cd server && python -m pytest`
- Pruebas end-to-end del frontend: `cd client && npm run test:e2e`

## Licencia

Este proyecto está licenciado bajo los términos de la licencia MIT de código abierto. Consulta el archivo [LICENSE](./LICENSE) para conocer los términos completos.

## Mantenedores

Puedes encontrar la lista de mantenedores en [CODEOWNERS](./.github/CODEOWNERS).

## Soporte

Este proyecto se proporciona tal cual, y puede actualizarse con el tiempo. Si tienes preguntas, por favor abre un issue.
