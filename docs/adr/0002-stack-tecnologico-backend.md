# ADR-0002 · Stack tecnológico backend

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 2, 5, 6
- **Fuente:** [Propuesta Temas 1, 2 y 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20401788), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706), [Tema 5](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20423458) y [Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953).

## Contexto

Se necesita un stack mantenible por un equipo pequeño, con librerías que
declaren soporte para Django 6.1 y sin piezas de infraestructura que no tengan
un uso real todavía.

## Decisión

| Pieza | Decisión |
|---|---|
| Framework | Django 6.1.x |
| Base de datos | PostgreSQL + psycopg 3 |
| ORM / migraciones | Django ORM + migraciones (ADR-0004) |
| Autenticación y MFA | `django-allauth` 65.23.1: Microsoft Entra ID, cuentas locales y TOTP (ADR-0005) |
| Auditoría | `django-simple-history` (ADR-0008) |
| Reportes | WeasyPrint + qrcode |
| Backoffice | Django Admin (solo `GLOBAL`; ADR-0006) |
| Configuración | `django-environ` (ADR-0007) |
| Calidad | Ruff (lint y formato) y pytest (pruebas) |
| Dependencias | `uv` con `pyproject.toml` + `uv.lock` (ADR-0003) |
| Entorno local | Docker Compose |

Las versiones exactas de las librerías quedan fijadas en `uv.lock`.

## Alternativas descartadas

- **`mozilla-django-oidc` 5.0.2 y `django-two-factor-auth` 1.18.1:** no
  declaraban soporte para Django 6.1; habrían obligado a sumar dos librerías
  sin soporte declarado. `django-allauth` cubre SSO Microsoft, cuentas locales
  y TOTP.
- **Rust:** evaluado y diferido; solo se consideraría como servicio aparte si
  hiciera falta (por ejemplo, ingesta de telemetría). La aplicación principal
  es Python + Django.
- **Ruff** reemplaza a flake8/black/isort como linter y formatter únicos.

## Consecuencias

- Stack acotado, con dependencias que declaran soporte para Django 6.1.
- Las librerías auxiliares propuestas sin objeción (`django-filter`,
  `django-import-export`, `django-storages` + Pillow, Gunicorn + WhiteNoise) se
  confirman al montar el entorno del Módulo 0.

## Decisiones relacionadas

ADR-0003 (estructura y `uv`), ADR-0004 (base de datos), ADR-0005
(autenticación), ADR-0007 (configuración), ADR-0008 (auditoría).

## Propuestas abiertas

No forman parte de esta decisión; siguen en discusión en la discusión #11:

- **Versión de PostgreSQL:** PostgreSQL 18 para producción (propuesta de
  @gajhomia) frente a PostgreSQL 19.0 (propuesta de @DesamttoOMIA).
- **Versión de Python:** Python 3.15 condicionado a que el CI confirme que
  todas las dependencias instalan; alternativa 3.14 si alguna falla
  (propuesta de @gajhomia).
- **API JSON `django-ninja` desde el Módulo 0** (propuesta de @gajhomia).
- **Diferir Celery 5 + Redis 7** hasta que exista una tarea real (propuesta de
  @gajhomia).
- **Frontend:** React + TypeScript + Vite + Mantine + TanStack Table + React
  Router + `vite-plugin-pwa`, pruebas con Vitest + Playwright, en reemplazo de
  HTMX 2, Alpine 3, Tailwind 4, DaisyUI, FullCalendar, SortableJS y Chart.js.
- **Sincronización:** PowerSync autoalojado (edición Open) o sincronización
  propia; PWA primero y Capacitor si el spike lo exige.
