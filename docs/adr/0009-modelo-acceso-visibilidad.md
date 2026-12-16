# ADR-0009 · Modelo de acceso y visibilidad

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 12
- **Fuente:** [Propuesta Temas 1, 2 y 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20401788), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706) y [Tema 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456280).

## Contexto

OMIA SAS es una sola organización que atiende varios clientes finales en
distintos campos bajo contratos. No es un SaaS multi-tenant: el aislamiento se
resuelve por visibilidad según el alcance de cada usuario (estilo record rules
de Odoo), con scope por fila más flexible que el rol global de Odoo.

## Decisión

- **Organización única OMIA SAS**, sin `tenant_id`; el aislamiento es por
  visibilidad de alcance.
- **Jerarquía de datos:**

  ```text
  OMIA SAS (organización única)
  └── Cliente final
      └── Contrato (vigencia, estado)
          └── Campo / Sede (relación M2M contrato-campo)
              └── Ubicación (jerárquica)
                  └── Equipo / Activo
  ```

- **`AccesoUsuario`:** varias filas por usuario; cada fila asigna un rol en un
  alcance.
  - `user` (FK User)
  - `rol` (Admin, Supervisor, Técnico, Solicitante)
  - `alcance_tipo` (`GLOBAL`, `CLIENTE`, `CONTRATO`, `CAMPO`)
  - FK nullable `cliente` / `contrato` / `campo` según el alcance
    (`CheckConstraint`: solo uno lleno)
  - `activo` (bool)
- **Alcance efectivo por request:** si el usuario tiene una fila `GLOBAL`, ve
  todo. Si no, es la **unión** de:
  - contratos de los clientes asignados (incluye contratos nuevos de ese
    cliente),
  - contratos asignados,
  - contratos que cubren los campos asignados.
- **Reglas de enforcement:**
  - Middleware resuelve `request.acceso` al inicio de cada request.
  - `visible_to(user)` filtra siempre por alcance; sin alcance devuelve vacío
    (**fail-closed**).
  - Escritura sobre un objeto fuera de alcance → **404** (no 403, para no
    filtrar existencia).
  - Validar pertenencia al crear/editar: un equipo u orden debe estar dentro
    del alcance y del campo/contrato correcto.
  - Solo `GLOBAL` crea clientes/contratos y administra usuarios y accesos.
  - Tests obligatorios de fuga entre contratos/campos y de unión de alcances.
- El control se implementa en la aplicación (middleware, selectors y
  services), no en la base de datos; RLS no forma parte del Módulo 0.

## Alternativas descartadas

- **Multi-tenant con `tenant_id`:** OMIA es una sola organización; no aplica.
- **Rol global sin alcance por fila (como Odoo):** se necesita que un usuario
  pueda tener distinto rol/alcance en cada contrato o campo.
- **RLS en PostgreSQL en el Módulo 0:** se deja fuera; el enforcement vive en
  la aplicación y RLS queda como respaldo opcional posterior.

## Consecuencias

- El alcance se compone por unión de asignaciones; agregar una asignación no
  requiere duplicar datos.
- Los tests de fuga de alcance son obligatorios.
- El catálogo de roles y sus permisos de acción se definen en la etapa de
  negocio o vía roles configurables (ver propuestas abiertas).

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0006 (sesiones y permisos), ADR-0007 (media
privada).

## Propuestas abiertas

No forman parte de esta decisión; siguen en discusión en la discusión #11:

- **Aplicar el alcance dos veces:** al bajar datos (reglas de sincronización) y
  al escribir (`services` en Django).
- **Reglas por modelo** además del alcance cuando haga falta (por ejemplo, "el
  técnico ve sus avisos y los de su campo").
- **Selector de contrato activo** para quien maneja varios contratos.
- **Caso pendiente:** si dos contratos cubren el mismo campo (por ejemplo SOM y
  SIM), un técnico del contrato A vería los equipos del contrato B. ¿Hace falta
  una relación equipo ↔ contrato para el alcance?
- **Roles configurables como datos** (ver ADR-0006).
