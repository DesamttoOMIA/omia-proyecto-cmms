# ADR-0002 · Stack tecnológico backend

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 2, 5, 6
- **Fuente:** [Propuesta Temas 1, 2 y 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20401788), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706), [respuesta a las 8 preguntas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Temas 1 y 2](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464599) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

Se necesita un stack mantenible por un equipo pequeño, con librerías que
declaren soporte para Django 6.1, con interfaz local-first desde la Entrega 1
y sin piezas de infraestructura que no tengan un uso real todavía.

## Decisión

| Pieza | Decisión |
|---|---|
| Lenguaje | Python 3.15 (3.15.3), condicionado a que el CI confirme que todas las dependencias instalan en 3.15; si alguna falla, se usa 3.14 y se documenta |
| Framework | Django 6.1.x |
| Base de datos | PostgreSQL 18 + psycopg 3 en local, CI y producción (misma versión mayor) |
| ORM / migraciones | Django ORM + migraciones (ADR-0004) |
| API | `django-ninja` 1.8.0 desde el Módulo 0 (soporta Django 6.1; ADR-0012) |
| Frontend | React + TypeScript + Vite + Mantine (ADR-0011) |
| Autenticación y MFA | `django-allauth` 65.23.x: Microsoft Entra ID, cuentas locales y TOTP (ADR-0005; versión exacta en `uv.lock`) |
| Auditoría | `django-simple-history` (ADR-0008) |
| Reportes | WeasyPrint + qrcode |
| Backoffice | Django Admin (solo `GLOBAL`; ADR-0006) |
| Configuración | `django-environ` (ADR-0007) |
| Tareas en segundo plano | Celery 5 + Redis 7 diferidos hasta que exista una tarea real |
| Calidad | Ruff (lint y formato), pytest (backend), Vitest + Playwright (frontend) |
| Dependencias | `uv` con `pyproject.toml` + `uv.lock` (ADR-0003) |
| Entorno local | Docker Compose |

Las versiones exactas de las librerías quedan fijadas en `uv.lock`.

## Alternativas descartadas

- **`mozilla-django-oidc` 5.0.2 y `django-two-factor-auth` 1.18.1:** no
  declaraban soporte para Django 6.1; habrían obligado a sumar dos librerías
  sin soporte declarado. `django-allauth` cubre SSO Microsoft, cuentas locales
  y TOTP.
- **HTMX + Alpine + Tailwind + DaisyUI:** descartados al adoptar local-first
  con app cliente React (ADR-0010, ADR-0011).
- **Rust:** evaluado y diferido; solo se consideraría como servicio aparte si
  hiciera falta (por ejemplo, ingesta de telemetría). La aplicación principal
  es Python + Django.
- **Ruff** reemplaza a flake8/black/isort como linter y formatter únicos.

## Consecuencias

- Stack acotado, con dependencias que declaran soporte para Django 6.1.
- PostgreSQL 18 en todos los entornos evita diferencias entre desarrollo, CI
  y producción.
- Las librerías auxiliares propuestas sin objeción (`django-filter`,
  `django-import-export`, `django-storages` + Pillow, Gunicorn + WhiteNoise) se
  confirman al montar el entorno del Módulo 0.

## Decisiones relacionadas

ADR-0003 (estructura y `uv`), ADR-0004 (base de datos), ADR-0005
(autenticación), ADR-0007 (configuración), ADR-0008 (auditoría), ADR-0011
(frontend), ADR-0012 (API).
