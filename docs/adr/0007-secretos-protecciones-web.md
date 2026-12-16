# ADR-0007 · Secretos, configuración y protecciones web

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 6
- **Fuente:** [Propuesta Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953) y [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456265).

## Contexto

La aplicación maneja datos de clientes, contratos y campos. Los secretos no
deben vivir en el repositorio, la configuración por defecto debe ser segura y
los archivos adjuntos no pueden quedar accesibles por URL adivinable.

## Decisión

### Secretos y configuración

- `django-environ`; `.env` fuera de git y `.env.example` en el repositorio.
- `SECRET_KEY` por entorno, **sin valor por defecto en producción**.
- `DEBUG=False` por defecto (`True` solo en `local.py`).
- `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS` y `ENTRA_TENANT_ID` desde entorno.
- `manage.py check --deploy` en CI y producción.

### Protecciones web

- **CSRF activo en todos los POST** (la integración con HTMX queda supeditada a
  la decisión de frontend).
- **HTTPS obligatorio en producción:** `SECURE_SSL_REDIRECT`, HSTS y proxy
  headers.
- Headers: `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin`
  y `SecurityMiddleware`.

### Archivos y media

- **Media privada por defecto desde el Módulo 0:** nunca se sirve directo por
  Nginx/WhiteNoise.
- La descarga se valida con `visible_to` (URL firmada en S3/MinIO); en local se
  sirve por una vista con login.
- Límites de tamaño y tipo al subir archivos.

### Diferido al endurecimiento posterior

- CSP estricta, `django-axes`/rate limiting de login, Sentry y pentest.

## Alternativas descartadas

- **Servir `media/` directo desde el servidor web:** expone archivos de un
  contrato/campo por URL adivinable; se descartó.
- **Configuración con secretos en el repo o defaults inseguros:** se prefiere
  fallar ruidosamente si falta una variable.

## Consecuencias

- La configuración insegura se detecta antes del despliegue.
- Los adjuntos quedan protegidos por alcance desde el primer módulo.
- La CSP estricta se hará cuando exista inventario de scripts/estilos del
  frontend elegido.

## Decisiones relacionadas

ADR-0002 (stack), ADR-0006 (sesiones y acceso), ADR-0009 (visibilidad).
