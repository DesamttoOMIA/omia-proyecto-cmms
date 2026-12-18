# ADR-0008 · Auditoría estilo Odoo ("quién hizo qué")

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 1, 6
- **Fuente:** [Propuesta Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456265), [respuesta · Núcleo tipo Odoo](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464596) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

Cada módulo debe permitir saber qué usuario hizo qué, al estilo de Odoo. Hay
que distinguir dos cosas: los cambios sobre datos de negocio (quién modificó
un registro) y los eventos de seguridad (quién inició sesión, quién aprobó un
invitado).

## Decisión

- **Auditoría por módulo:** cada módulo muestra quién creó o modificó un
  registro y cuándo.
- **Autoría en los modelos:** `core.ModeloBase` con `creado_por` /
  `actualizado_por` además de las marcas de tiempo (ADR-0015), para atribución
  básica en todo modelo de negocio.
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
- **Chatter y actividades** (ADR-0014) se incorporan como capa de
  colaboración por registro y **conviven** con `simple-history`: el chatter
  guarda notas, fotos y cambios rastreados (solo agrega, nunca edita) y
  `simple-history` mantiene la auditoría técnica de cada versión.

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

ADR-0002 (stack), ADR-0005 (identidad), ADR-0006 (acceso), ADR-0014
(chatter y actividades), ADR-0015 (modelo base).
