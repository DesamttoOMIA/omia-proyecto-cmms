# ADR-0003 · Estructura del repositorio

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 3
- **Fuente:** [Propuesta Tema 3](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20402212), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456205), [respuesta · Tema 3](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464601) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

El proyecto necesita separar la configuración de Django de los módulos de
negocio, mantener las pruebas cerca de cada app, versionar las decisiones de
arquitectura en el propio repositorio y alojar la app cliente en el mismo
repo, sin commitear artefactos generados ni secretos.

## Decisión

Un solo repositorio para backend, app cliente y documentación. Estructura
base:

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
├── frontend/                # app cliente React (ADR-0011)
│   ├── src/
│   │   ├── nucleo/          # kit tipo Odoo: lista, formulario, kanban, chatter, barra de estados
│   │   ├── datos/           # useAvisos(), useActivos()… (única puerta al sincronizador)
│   │   ├── plataforma/      # almacenamiento, cámara y login (para pasar a Capacitor sin tocar pantallas)
│   │   └── modulos/         # activos/, avisos/, …
│   ├── package.json
│   └── vite.config.ts
├── templates/               # solo correos, PDF y Django Admin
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
- **`frontend/`** aloja la app React; las carpetas `datos/` y `plataforma/`
  aíslan el sincronizador y Capacitor de las pantallas.
- **`templates/`** queda solo para correos, PDF y Django Admin.
- **`uv`** como gestor de dependencias con `pyproject.toml` + `uv.lock`.
- **Tests dentro de cada app** en `apps/<app>/tests/`; las pruebas del
  frontend viven con el código del frontend.
- **ADRs en `docs/adr/`**, con índice y plantilla.
- **No se commitean** archivos generados o compilados (`frontend/dist/`,
  `frontend/node_modules/`, `static/dist/`, caches), `venv/`, secretos ni
  archivos de agentes/IDE locales (`.opencode/`, `AGENTS.md`, `.agents/`,
  `skills-lock.json`).
- Los archivos de configuración local `.env` quedan fuera de git; solo se
  commitea `.env.example`.

## Alternativas descartadas

- **`pip` + `requirements.txt`:** se prefirió `uv` con lockfile reproducible.
- **Carpeta `tests/` única en la raíz:** se prefirió que cada app tenga sus
  propias pruebas.
- **Layout por defecto de Django (proyecto junto a las apps):** se prefirió
  separar `config/` de `apps/`.
- **Repos separados para backend y frontend:** un solo repo permite que un PR
  cambie modelo y pantalla a la vez.

## Consecuencias

- Cada app es autocontenida (código, migraciones y pruebas).
- Un PR puede incluir modelo, migración, servicio, vista, pruebas, frontend y
  ADR.
- Los artefactos de build se regeneran en CI/Docker y no ensucian el repo.

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0002 (stack), ADR-0007 (secretos), ADR-0011
(frontend).
