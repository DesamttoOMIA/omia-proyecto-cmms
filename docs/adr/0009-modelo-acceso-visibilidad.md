# ADR-0009 · Modelo de acceso y visibilidad

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 12
- **Fuente:** [Propuesta Temas 1, 2 y 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20401788), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706), [Tema 12 de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456280), [respuesta a las 8 preguntas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Tema 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464594) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

OMIA SAS es una sola organización que atiende varios clientes finales en
distintos campos bajo contratos. No es un SaaS multi-tenant: el aislamiento se
resuelve por visibilidad según el alcance de cada usuario (estilo record rules
de Odoo), con scope por fila más flexible que el rol global de Odoo.

## Decisión

- **Organización única OMIA SAS**, sin `tenant_id`; el aislamiento es por
  visibilidad de alcance.
- **El contrato es la frontera de autorización.** No hay actualmente contratos
  en OMIA que compartan campo ni equipos (el caso SIM/SOM fue una precaución,
  no un caso conocido). Si algún día aparece, se modela con relación
  **Equipo ↔ Contrato** y reglas por modelo.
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
  - `rol` (roles configurables como datos; ADR-0006)
  - `alcance_tipo` (`GLOBAL`, `CLIENTE`, `CONTRATO`, `CAMPO`)
  - FK nullable `cliente` / `contrato` / `campo` según el alcance, con
    `CheckConstraint` explícito por `alcance_tipo`:
    - `GLOBAL` → ninguna FK llena
    - `CLIENTE` → solo `cliente`
    - `CONTRATO` → solo `contrato`
    - `CAMPO` → `contrato` **y** `campo`
  - `activo` (bool)
  - El alcance `CAMPO` se interpreta como **`CONTRATO + CAMPO`**: el contrato
    y el campo forman la frontera; filtrar por campo no concede acceso por sí
    solo.
- **Alcance efectivo por request:** si el usuario tiene una fila `GLOBAL`, ve
  todo. Si no, es la **unión** de:
  - contratos de los clientes asignados (incluye contratos nuevos de ese
    cliente),
  - contratos asignados,
  - contratos/campos asignados (pares contrato-campo).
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
- **El alcance se aplica dos veces:** al bajar datos al dispositivo (reglas de
  sincronización, ADR-0010) y al escribir (`services` en Django).
- **Reglas por modelo** además del alcance cuando haga falta (por ejemplo, "el
  técnico ve sus avisos y los de su campo").
- **Selector de contrato activo** para quien maneja varios contratos.
- El control se implementa en la aplicación (middleware, selectors y
  services), no en la base de datos; RLS no forma parte del Módulo 0.

## Alternativas descartadas

- **Multi-tenant con `tenant_id`:** OMIA es una sola organización; no aplica.
- **Rol global sin alcance por fila (como Odoo):** se necesita que un usuario
  pueda tener distinto rol/alcance en cada contrato o campo.
- **Alcance `CAMPO` sin contrato:** permitiría ver equipos de otro contrato que
  comparta el mismo campo; se prefiere el par `CONTRATO + CAMPO`.
- **RLS en PostgreSQL en el Módulo 0:** se deja fuera; el enforcement vive en
  la aplicación y RLS queda como respaldo opcional posterior.

## Consecuencias

- El alcance se compone por unión de asignaciones; agregar una asignación no
  requiere duplicar datos.
- Los tests de fuga de alcance son obligatorios.
- El catálogo de roles y sus permisos de acción se definen en el TO-BE sobre
  roles configurables como datos (ADR-0006).

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0006 (sesiones y permisos), ADR-0007 (media
privada), ADR-0010 (local-first y sincronización).
