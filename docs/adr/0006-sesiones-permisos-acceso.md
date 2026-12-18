# ADR-0006 · Sesiones, permisos y control de acceso

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 6, 12
- **Fuente:** [Propuesta Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456265), [respuesta a las 8 preguntas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464603) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

La autorización debe ser fail-closed: sin rol/alcance activo no se ve nada, y
las vistas nuevas deben quedar protegidas por defecto. La sesión debe ser
revocable y cómoda para técnicos que trabajan en campo, incluso sin conexión.

## Decisión

### Sesiones y acceso

- **Sesiones en base de datos**; cookies `HttpOnly`, `Secure` en producción y
  `SameSite=Lax`; expiración de **2 semanas renovables** por actividad. La
  sesión de 2 semanas renovables aplica también sin conexión; el usuario debe
  conectarse para renovarla.
- **`LoginRequiredMiddleware`** activo: todo requiere sesión salvo login,
  registro de invitado por invitación, recuperación de contraseña e
  invitación.
- El **JWT de corta duración** para el sincronizador y la app nativa
  (ADR-0012) se renueva mientras la sesión de 2 semanas siga vigente; el spike
  define el mecanismo exacto (rotación/revocación).
- **Django Admin solo para superusuario `GLOBAL`**; `is_staff` por sí solo no
  da acceso a datos de negocio.
- **`AccesoUsuario`** es la única fuente de verdad de rol y alcance; el alcance
  se recalcula en cada request.
- **Fail-closed:** sin `AccesoUsuario` activo no hay visibilidad; escritura
  sobre un objeto fuera de alcance → **404** (no 403, para no filtrar la
  existencia del objeto).
- **Solo `GLOBAL`** administra usuarios, clientes, contratos y accesos.

### Roles y permisos

- **Roles configurables como datos**, agrupados por módulo y con niveles que se
  implican (como los grupos de Odoo). Para la Entrega 1 se cargan roles
  iniciales; el TO-BE los ajusta sin tocar código. El catálogo concreto de
  roles y qué puede hacer cada uno sobre cada entidad se define en la etapa de
  negocio.
- **Permisos de acción** (aprobar aviso, cerrar OT, firmar IDF) ligados a las
  transiciones del motor de flujos (ADR-0014), además de leer, crear, editar y
  archivar.

### Datos sin conexión y dispositivos

- **Ocultar no es lo mismo que no descargar:** lo que un rol no debe ver (por
  ejemplo, costos para técnicos) **no se sincroniza** al dispositivo.
- **Al cerrar sesión se borra la base local**; si se revoca un acceso, la
  siguiente sincronización elimina esos datos; toda escritura capturada sin
  señal se revalida al subir.
- **Lineamientos mínimos para celulares personales** (vigentes mientras IT de
  OMIA define la política formal): solo se sincroniza lo necesario para el
  alcance del usuario (sin costos ni datos sensibles); bloqueo del dispositivo
  (PIN/biometría), app en sandbox y evaluar cifrado de la SQLite local; cerrar
  sesión o revocar acceso borra la base local; revocación remota de
  sesiones/dispositivos y auditoría; las escrituras offline se revalidan al
  subir; posibilidad de desactivar captura offline en dispositivos personales
  o exigir equipo corporativo para roles sensibles.

### Diferido al endurecimiento posterior

- `django-axes`/rate limiting de login, CSP estricta, Sentry y pentest.

## Alternativas descartadas

- **Sesiones solo en cookie firmada:** no son revocables desde el servidor; se
  prefiere sesión en BD.
- **Respuesta 403 al acceso fuera de alcance:** filtra la existencia del
  objeto; se responde 404.
- **Permisos implícitos por `is_staff`:** se descartaron para reducir la
  superficie de acceso.
- **Catálogo fijo de roles con matriz en código:** se prefirió que los roles
  sean datos configurables por el TO-BE.

## Consecuencias

- Toda vista nueva queda protegida por defecto.
- El alcance puede revocarse y el acceso se recalcula en la siguiente request.
- Los roles y permisos de acción se configuran como datos, sin cambios de
  código para el TO-BE.

## Decisiones relacionadas

ADR-0005 (identidad), ADR-0007 (protecciones web), ADR-0009 (modelo de
acceso), ADR-0010 (local-first), ADR-0014 (motor de flujos).

## Pendiente externo

- **Política formal de OMIA sobre dispositivos personales:** se consulta con
  IT de OMIA; mientras tanto aplican los lineamientos mínimos de esta
  decisión.
