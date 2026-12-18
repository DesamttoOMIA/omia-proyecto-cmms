# ADR-0012 · API JSON con django-ninja

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 1, 2, 6
- **Fuente:** [Respuesta de @gajhomia · Temas 1 y 2](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706), [respuesta a las 8 preguntas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Temas 1 y 2](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464599), [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022) y [detalle de autenticación del sincronizador](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

La app cliente local-first necesita una API JSON desde el Módulo 0 para
sincronizar datos y enviar escrituras validadas por Django. Además, si el
spike elige PowerSync o Capacitor, el servicio de sincronización y la app
nativa no pueden depender de cookies de navegador. Las reglas de negocio y el
alcance deben seguir viviendo en un único lugar (`services`).

## Decisión

- **`django-ninja` 1.8.0** (declara soporte para Django 6.1) como framework de
  la API desde el Módulo 0.
- **API versionada** (`/api/v1/...`) con **documentación OpenAPI**.
- **Autenticación:**
  - API desde la **PWA/navegador**: sesión con cookie y CSRF activo en los POST
    (ADR-0006, ADR-0007).
  - **Servicio de sincronización** (PowerSync si se elige) y **app nativa**
    (Capacitor si se elige): **JWT de corta duración emitido por Django**, no
    cookie (las cookies dan problemas en la app nativa y el servicio de
    sincronización no es un navegador). El spike confirma el mecanismo
    (emisión, expiración, renovación/revocación).
- **La validación de reglas de negocio y alcance sigue en `services`**; la API
  no duplica lógica y pasa por `visible_to`.
- Fuera de alcance → **404**.
- Los endpoints de escritura aceptan clave de idempotencia para reintentos de
  sincronización y numeración sin huecos (ADR-0013).
- La lógica de negocio se expone a la app cliente sin acoplarla al ORM: los
  endpoints delegan en `services`/`selectors`.

## Alternativas descartadas

- **Django REST Framework:** se prefirió `django-ninja` por tipado con
  Pydantic, menos boilerplate y OpenAPI integrado.
- **API diferida hasta una fase posterior de PWA:** incompatible con
  local-first desde la Entrega 1; la app cliente la necesita desde el Módulo 0.
- **Solo cookie de sesión para todo:** las cookies no funcionan bien en la app
  nativa y no son el mecanismo natural para un servicio de sincronización.

## Consecuencias

- El backend debe mantener un contrato de API versionado y compatible con las
  apps instaladas.
- Los tests de API cubren autenticación, CSRF/cookie, tokens, alcance y
  validación de escrituras offline.
- La autenticación del sincronizador queda supeditada a lo que confirme el
  spike (PowerSync o sincronización propia; PWA o Capacitor).

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0005 (identidad), ADR-0006 (sesiones y acceso),
ADR-0007 (CSRF), ADR-0009 (alcance), ADR-0010 (local-first), ADR-0013
(numeración).
