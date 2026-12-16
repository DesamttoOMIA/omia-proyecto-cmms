# ADR-0003 · Estructura del repositorio

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 3
- **Fuente:** [Propuesta Tema 3](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20402212) y [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456205).

## Contexto

El proyecto necesita separar la configuración de Django de los módulos de
negocio, mantener las pruebas cerca de cada app y versionar las decisiones de
arquitectura en el propio repositorio, sin commitear artefactos generados ni
secretos.

## Decisión

Un solo repositorio para backend y documentación (y, si se aprueba, la app
cliente). Estructura base:

```text
omia-proyecto-cmms/
├── config/                  # proyecto Django: settings/ (base, local, production), urls.py, wsgi.py
├── apps/
│   └── <app>/
│       ├── admin.py
│       ├── apps.py
│       ├── migrations/
│       ├── models.py
│       ├── selectors.py     # consultas / lecturas
│       ├── services.py      # lógica de negocio + validación de alcance
│       ├── urls.py
│       ├── views.py
│       └── tests/
├── docs/
│   └── adr/                 # decisiones de arquitectura versionadas
├── .github/                 # workflows, plantillas, CODEOWNERS
├── pyproject.toml           # dependencias y configuración de herramientas
├── uv.lock                  # lockfile reproducible
├── .env.example             # plantilla de variables (sí se commitea)
├── docker-compose.yml
├── CONTRIBUTING.md
├── README.md
├── SECURITY.md
└── LICENSE
```

- **`config/` + `apps/<app>/`** en la raíz (no el layout por defecto de
  Django).
- **`uv`** como gestor de dependencias con `pyproject.toml` + `uv.lock`.
- **Tests dentro de cada app** en `apps/<app>/tests/`.
- **ADRs en `docs/adr/`**, con índice y plantilla.
- **No se commitean** archivos generados o compilados (`static/dist/`,
  `frontend/dist/`, `node_modules/`, caches), `venv/`, secretos ni archivos de
  agentes/IDE locales (`.opencode/`, `AGENTS.md`, `.agents/`,
  `skills-lock.json`).
- Los archivos de configuración local `.env` quedan fuera de git; solo se
  commitea `.env.example`.

## Alternativas descartadas

- **`pip` + `requirements.txt`:** se prefirió `uv` con lockfile reproducible.
- **Carpeta `tests/` única en la raíz:** se prefirió que cada app tenga sus
  propias pruebas.
- **Layout por defecto de Django (proyecto junto a las apps):** se prefirió
  separar `config/` de `apps/`.

## Consecuencias

- Cada app es autocontenida (código, migraciones y pruebas).
- Un PR puede incluir modelo, migración, servicio, vista, pruebas y ADR.
- Los artefactos de build se regeneran en CI/Docker y no ensucian el repo.

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0002 (stack), ADR-0007 (secretos).

## Propuestas abiertas

No forman parte de esta decisión; siguen en discusión en la discusión #11:

- **Agregar `frontend/`** (app React: `src/nucleo/`, `src/datos/`,
  `src/plataforma/`, `src/modulos/`, `package.json`, `vite.config.ts`) y dejar
  `templates/` solo para correos, PDF y Django Admin (ajuste de @gajhomia
  supeditado a la decisión de frontend).
- **`frontend/dist/` y `frontend/node_modules/`** tampoco se suben al repo.
- **Quitar las carpetas de HTMX/Tailwind** (`static/src/`, `static/dist/` y
  plantillas de interfaz) si se aprueba React + Mantine.
