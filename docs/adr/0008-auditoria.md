# ADR-0008 · Auditoría estilo Odoo ("quién hizo qué")

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 1, 6
- **Fuente:** [Propuesta Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953) y [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456265).

## Contexto

Cada módulo debe permitir saber qué usuario hizo qué, al estilo de Odoo. Hay
que distinguir dos cosas: los cambios sobre datos de negocio (quién modificó
un registro) y los eventos de seguridad (quién inició sesión, quién aprobó un
invitado).

## Decisión

- **Auditoría por módulo:** cada módulo muestra quién creó o modificó un
  registro y cuándo.
- **Autoría en los modelos:** `core.BaseModel` con `created_by`/`updated_by`
  además de las marcas de tiempo, para atribución básica en todo modelo de
  negocio.
- **`django-simple-history`** en los modelos de negocio: cada registro guarda
  quién lo creó/modificó y cuándo, con una pantalla **"Historial"** por
  registro.
- **Registro de eventos de seguridad** visible para `GLOBAL`:
  - login correcto y fallido,
  - logout,
  - configuración o reset de 2FA,
  - registro, aprobación o rechazo de invitados,
  - cambios en `AccesoUsuario`.
- **Acciones hechas desde Django Admin** registradas igual que las de la
  aplicación.
- El **chatter** completo de Odoo (mensajes, actividades y adjuntos por
  registro) no entra en esta decisión.

## Alternativas descartadas

- **Solo `django-simple-history`:** audita cambios de datos, pero no eventos de
  sesión/autenticación; por eso se separa el registro de eventos de seguridad.
- **Tablas de auditoría escritas a mano:** `simple-history` ya resuelve la
  atribución por fila.

## Consecuencias

- Trazabilidad de datos y de accesos sin mezclar ambos registros.
- Las pantallas de historial se agregan por módulo cuando existan entidades de
  negocio.

## Decisiones relacionadas

ADR-0002 (stack), ADR-0005 (identidad), ADR-0006 (acceso).

## Propuestas abiertas

No forman parte de esta decisión; siguen en discusión en la discusión #11:

- **`core.ModeloBase` con campos de sincronización** (`capturado_en`,
  `recibido_en`, `actualizado_en`, `archivado_en`) y PK UUIDv7 (propuesta de
  @gajhomia en el Tema 5).
- **Chatter como parte del núcleo tipo Odoo del Módulo 0:** línea de tiempo por
  registro con notas, fotos y cambios rastreados; solo agrega, nunca edita, y
  convive con `simple-history` (propuesta de @gajhomia).
- **Actividades** ("Mis pendientes" por usuario) como parte del mismo núcleo.
