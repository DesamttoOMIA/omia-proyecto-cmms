# ADR-0004 · Base de datos y gestión del esquema

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 5
- **Fuente:** [Propuesta Tema 5](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20423458) y [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456248).

## Contexto

El dominio real del CMMS (entidades, campos, relaciones y estados) todavía no
está definido; fijar tablas ahora sería adivinar. Hace falta sí dejar
resueltos el motor de base de datos y cómo se versiona el esquema junto al
código.

## Decisión

- **Motor:** PostgreSQL con `psycopg 3`.
- **Gestión del esquema:** Django ORM + migraciones (`makemigrations` /
  `migrate`) como único mecanismo; sin SQL manual para cambios de esquema.
- **Diferir el modelo de negocio** a la sesión de alcance con el cliente
  (TO-BE): tablas, campos, relaciones, estados, catálogos, datos semilla
  reales, adjuntos por entidad y si `Ubicación` pertenece a `organizacion` o a
  `activos`.
- En el Módulo 0 solo se define la base técnica y mecanismos genéricos que el
  TO-BE pueda configurar sin reconstruir.

## Alternativas descartadas

- **Gestionar el esquema con SQL manual o herramientas externas:** se descartó
  para versionar cada cambio con el código en el mismo PR y mantener un único
  dueño del esquema.
- **Fijar ya el modelo de datos del negocio:** prematuro sin el alcance del
  TO-BE.

## Consecuencias

- Cada cambio de esquema viaja en un PR con su migración y su prueba.
- El modelo de negocio queda bloqueado hasta la sesión de alcance con el
  cliente.
- Las recomendaciones del Tema 5 que no fueron ratificadas explícitamente se
  retoman al modelar el TO-BE.

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0002 (stack), ADR-0009 (modelo de acceso).

## Propuestas abiertas

No forman parte de esta decisión; siguen en discusión en la discusión #11:

- **Convertir en decididas** (propuesta de @gajhomia):
  - PK **UUIDv7** en todos los modelos.
  - `core.ModeloBase` con `id`, `capturado_en` (hora del dispositivo),
    `recibido_en` (hora del servidor), `actualizado_en`, `creado_por`,
    `actualizado_por` y `archivado_en`.
  - FKs de negocio con `PROTECT`, `TextChoices` + `CheckConstraint`,
    `USE_TZ=True` (almacenar UTC, mostrar en `America/Bogota`) e índices por
    alcance.
  - Comando idempotente de datos iniciales empezando por la taxonomía
    **ISO 14224** (Pl.IGM.01-03).
  - **Replicación lógica** activada en PostgreSQL (para el sincronizador, si se
    adopta).
  - Mecanismos genéricos: tipos de documento como datos con campos exigidos por
    tipo, árbol genérico de ubicaciones y equipos de profundidad variable, y
    código externo por contrato (el número SAP es del cliente; se guarda como
    referencia y el CMMS mantiene su propia numeración).
- **Versión de PostgreSQL:** 18 para producción (propuesta de @gajhomia) frente
  a 19.0 (propuesta de @DesamttoOMIA).
- **Recomendaciones del Tema 5 no ratificadas aún:** nombres en español
  `snake_case`, `BaseModel` con timestamps/autoría, FKs `PROTECT`,
  `TextChoices` + `CheckConstraint`, únicos compuestos por alcance,
  `DecimalField` para dinero/medidas, `JSONField` solo para extras, política de
  migraciones (`makemigrations --check` en CI), `seed_dev` idempotente, sin RLS
  en el Módulo 0 y full-text/extensiones diferidas.
