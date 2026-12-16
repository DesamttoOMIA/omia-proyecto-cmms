# Decisiones de arquitectura (ADR)

Registro versionado de las decisiones técnicas del CMMS de OMIA SAS. Cada ADR
explica el contexto, la decisión, las consecuencias y lo que queda pendiente.

- **Discusión de origen:** [Módulo 0 · Base de la aplicación (brainstorm)](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11)
- **Índice de acuerdos:** tabla "Decisiones tomadas" en el cuerpo de la
  discusión #11.
- **Estado de una decisión:** `Propuesta`, `Aceptada`, `Reemplazada por ADR-XXXX`
  o `Rechazada`.
- **Regla:** una decisión aceptada no se edita; si cambia, se crea un ADR nuevo
  que la reemplace y se actualiza el estado del anterior.
- **Cómo crear uno:** copiar [`plantilla.md`](plantilla.md), usar el siguiente
  número secuencial de cuatro dígitos y abrir un PR a `dev` con el label
  `type/docs` (revisión cruzada obligatoria).

Las propuestas que **aún no están acordadas** no se documentan como decisiones;
se listan en la sección "Propuestas en discusión" de la discusión #11.

## Índice

| ADR | Tema(s) | Decisión | Estado |
|---|---|---|---|
| [ADR-0001](0001-arquitectura-backend.md) | 1, 12 | Arquitectura del backend: Django autoridad, monolito modular, capas y PostgreSQL | Aceptada |
| [ADR-0002](0002-stack-tecnologico-backend.md) | 2, 6 | Stack tecnológico backend | Aceptada |
| [ADR-0003](0003-estructura-repositorio.md) | 3 | Estructura del repositorio y de las apps | Aceptada |
| [ADR-0004](0004-base-de-datos-orm.md) | 5 | Base de datos, ORM y gestión del esquema | Aceptada |
| [ADR-0005](0005-identidad-autenticacion.md) | 6 | Tipos de usuario, SSO Entra ID, 2FA e invitados | Aceptada |
| [ADR-0006](0006-sesiones-permisos-acceso.md) | 6, 12 | Sesiones, permisos y control de acceso | Aceptada |
| [ADR-0007](0007-secretos-protecciones-web.md) | 6 | Secretos, configuración y protecciones web | Aceptada |
| [ADR-0008](0008-auditoria.md) | 1, 6 | Auditoría estilo Odoo ("quién hizo qué") | Aceptada |
| [ADR-0009](0009-modelo-acceso-visibilidad.md) | 12 | Modelo de acceso y visibilidad por alcance | Aceptada |
