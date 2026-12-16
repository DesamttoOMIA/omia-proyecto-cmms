# ADR-0006 · Sesiones, permisos y control de acceso

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 6, 12
- **Fuente:** [Propuesta Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456265) y [Tema 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456280).

## Contexto

La autorización debe ser fail-closed: sin rol/alcance activo no se ve nada, y
las vistas nuevas deben quedar protegidas por defecto. La sesión debe ser
revocable y cómoda para técnicos que trabajan en campo.

## Decisión

- **Sesiones en base de datos**; cookies `HttpOnly`, `Secure` en producción y
  `SameSite=Lax`; expiración de **2 semanas renovables** por actividad.
- **`LoginRequiredMiddleware`** activo: todo requiere sesión salvo login,
  registro de invitado, recuperación de contraseña e invitación.
- **Django Admin solo para superusuario `GLOBAL`**; `is_staff` por sí solo no
  da acceso a datos de negocio.
- **`AccesoUsuario`** es la única fuente de verdad de rol y alcance; el alcance
  se recalcula en cada request.
- **Fail-closed:** sin `AccesoUsuario` activo no hay visibilidad; escritura
  sobre un objeto fuera de alcance → **404** (no 403, para no filtrar la
  existencia del objeto).
- **Solo `GLOBAL`** administra usuarios, clientes, contratos y accesos.
- **Diferidos** al endurecimiento posterior: `django-axes`/rate limiting de
  login, CSP estricta, Sentry y pentest.

## Alternativas descartadas

- **Sesiones solo en cookie firmada:** no son revocables desde el servidor; se
  prefiere sesión en BD.
- **Respuesta 403 al acceso fuera de alcance:** filtra la existencia del
  objeto; se responde 404.
- **Permisos implícitos por `is_staff`:** se descartaron para reducir la
  superficie de acceso.

## Consecuencias

- Toda vista nueva queda protegida por defecto.
- El alcance puede revocarse y el acceso se recalcula en la siguiente request.
- La matriz detallada de roles queda pendiente de la etapa de negocio.

## Decisiones relacionadas

ADR-0005 (identidad), ADR-0007 (protecciones web), ADR-0009 (modelo de
acceso).

## Propuestas abiertas

No forman parte de esta decisión; siguen en discusión en la discusión #11:

- **Roles configurables como datos** (agrupados por módulo y con niveles que se
  implican, como los grupos de Odoo; roles iniciales en la Entrega 1) en lugar
  de un catálogo fijo de roles y matriz detallada en la etapa de negocio
  (propuesta de @gajhomia).
- **Permisos de acción** (aprobar aviso, cerrar OT, firmar IDF) ligados a las
  transiciones del motor de flujos, además de leer, crear, editar y archivar.
- **Sesión de 2 semanas renovables también sin conexión**, renovándola al
  conectarse.
- **Ocultar no es lo mismo que no descargar:** lo que un rol no debe ver (por
  ejemplo costos para técnicos) no se sincroniza al dispositivo.
- **Al cerrar sesión se borra la base local**; si se revoca un acceso, la
  siguiente sincronización elimina esos datos; toda escritura capturada sin
  señal se revalida al subir.
- **Aplicar el alcance dos veces:** al bajar datos (reglas de sincronización) y
  al escribir (`services`); reglas por modelo cuando haga falta (por ejemplo,
  "el técnico ve sus avisos y los de su campo") y selector de contrato activo.
- **Caso pendiente:** si dos contratos cubren el mismo campo (por ejemplo SOM y
  SIM), ¿se necesita una relación equipo ↔ contrato para el alcance?
