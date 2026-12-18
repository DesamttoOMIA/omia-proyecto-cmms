# ADR-0004 · Base de datos y gestión del esquema

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 5
- **Fuente:** [Propuesta Tema 5](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20423458), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456248), [respuesta · Tema 5](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464602) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

El dominio real del CMMS (entidades, campos, relaciones y estados) todavía no
está definido; fijar tablas ahora sería adivinar. Hace falta sí dejar
resueltos el motor de base de datos y cómo se versiona el esquema junto al
código.

## Decisión

- **Motor:** PostgreSQL 18 con `psycopg 3` en local, CI y producción.
- **Gestión del esquema:** Django ORM + migraciones (`makemigrations` /
  `migrate`) como único mecanismo; sin SQL manual para cambios de esquema.
- **Diferir el modelo de negocio** a la sesión de alcance con el cliente
  (TO-BE): tablas, campos, relaciones, estados, catálogos, datos semilla
  reales, adjuntos por entidad y si `Ubicación` pertenece a `organizacion` o a
  `activos`.
- En el Módulo 0 solo se define la base técnica y mecanismos genéricos que el
  TO-BE pueda configurar sin reconstruir (ADR-0015).

## Alternativas descartadas

- **Gestionar el esquema con SQL manual o herramientas externas:** se descartó
  para versionar cada cambio con el código en el mismo PR y mantener un único
  dueño del esquema.
- **Fijar ya el modelo de datos del negocio:** prematuro sin el alcance del
  TO-BE.
- **PostgreSQL 19.0:** recién publicada y con funciones revertidas; se prefiere
  18 (estable) y se reevalúa 19.x cuando exista versión menor estable y
  soporte confirmado del proveedor/sincronizador.

## Consecuencias

- Cada cambio de esquema viaja en un PR con su migración y su prueba.
- El modelo de negocio queda bloqueado hasta la sesión de alcance con el
  cliente.
- El modelo base y las convenciones de datos aceptadas (UUIDv7,
  `core.ModeloBase`, FKs `PROTECT`, `TextChoices` + `CheckConstraint`,
  `USE_TZ`, índices por alcance, semilla ISO 14224, replicación lógica y
  mecanismos genéricos) están en ADR-0015.

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0002 (stack), ADR-0009 (modelo de acceso),
ADR-0015 (modelo base y convenciones de datos).

## Notas de implementación

Las recomendaciones restantes del Tema 5 (nombres en español `snake_case`,
`DecimalField` para dinero/medidas, `JSONField` solo para extras, política de
migraciones con `makemigrations --check` en CI, comando `seed_dev` idempotente,
sin RLS en el Módulo 0, full-text/extensiones diferidas) se ratifican al
modelar el TO-BE.
