# Pets workshop

*Read this in other languages: [Español](./README.es.md)*

This repository contains the project for two guided workshops to explore various GitHub features. The project is a website for a fictional dog shelter, with a [Flask](https://flask.palletsprojects.com/en/stable/) backend using [SQLAlchemy](https://www.sqlalchemy.org/) and [Astro](https://astro.build/) frontend using [Svelte](https://svelte.dev/) for dynamic pages.

## Getting started

> **[Get started learning about development with GitHub!](./content/README.md)**

## How to run the project

### Prerequisites

- [Python 3](https://www.python.org/) (with `pip`)
- [Node.js](https://nodejs.org/) (with `npm`)

### Quick start (recommended)

A helper script sets up a Python virtual environment, installs both the backend and frontend dependencies, and starts both servers for you.

- On macOS/Linux (or Git Bash on Windows):

  ```sh
  ./scripts/start-app.sh
  ```

- On Windows (PowerShell):

  ```powershell
  ./scripts/start-app.ps1
  ```

Once running:

- The backend Flask API is available at [http://localhost:5100](http://localhost:5100) (e.g. [http://localhost:5100/api/dogs](http://localhost:5100/api/dogs)).
- The frontend Astro/Svelte site is available at [http://localhost:4321](http://localhost:4321).

Press `Ctrl+C` to stop both servers.

> [!NOTE]
> The backend only exposes API routes — there is no page at the bare [http://localhost:5100](http://localhost:5100) root, so opening it directly will show a `404 Not Found`. That's expected. Use one of its endpoints instead, e.g. [http://localhost:5100/api/dogs](http://localhost:5100/api/dogs) or [http://localhost:5100/api/dogs/1](http://localhost:5100/api/dogs/1). To browse the actual site, go to [http://localhost:4321](http://localhost:4321).
>
> [!NOTE]
> The scripts create/activate a Python virtual environment (`venv/`) automatically. If activation doesn't happen automatically (for example, PowerShell blocks `Activate.ps1` due to its execution policy), activate it yourself before installing/running:
>
> ```powershell
> # PowerShell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass  # only for this session, if activation is blocked
> ./venv/Scripts/Activate.ps1
> ```
>
> ```sh
> # bash / Git Bash
> source venv/Scripts/activate   # on macOS/Linux: source venv/bin/activate
> ```
>
> Your prompt should then be prefixed with `(venv)`. To leave the environment when you're done, run `deactivate`.

### Running manually

If you prefer to start each part yourself:

#### Backend (Flask API)

```sh
cd server
python -m venv ../venv        # first time only
source ../venv/bin/activate   # on Windows: ../venv/Scripts/activate
pip install -r requirements.txt
python app.py
```

The API will run on [http://localhost:5100](http://localhost:5100).

#### Frontend (Astro/Svelte)

```sh
cd client
npm install
npm run dev
```

The site will run on [http://localhost:4321](http://localhost:4321).

### Running tests

- Backend tests: `cd server && python -m pytest`
- Frontend end-to-end tests: `cd client && npm run test:e2e`

## License 

This project is licensed under the terms of the MIT open source license. Please refer to the [LICENSE](./LICENSE) for the full terms.

## Maintainers 

You can find the list of maintainers in [CODEOWNERS](./.github/CODEOWNERS).

## Support

This project is provided as-is, and may be updated over time. If you have questions, please open an issue.
