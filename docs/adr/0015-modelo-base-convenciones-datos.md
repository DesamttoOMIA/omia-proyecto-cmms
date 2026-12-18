# ADR-0015 · Modelo base y convenciones de datos

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 5, 1
- **Fuente:** [Respuesta de @gajhomia · Tema 5](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456248), [respuesta · Tema 5](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464602) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

Con local-first (ADR-0010) los registros nacen en el dispositivo sin servidor;
hace falta una PK generable en el cliente y ordenable por tiempo, separar la
hora real de captura de la hora de recepción en el servidor (útil para
MTBF/MTTR: el reporte de falla puede ocurrir horas antes de sincronizar),
conservar autoría y archivado, y dejar mecanismos genéricos para que el TO-BE
no tenga que reconstruir el modelo.

## Decisión

### Claves, modelo base y convenciones

- **PK UUIDv7** en todos los modelos (generable en el dispositivo, ordenable
  por tiempo, seguro en URLs).
- **`core.ModeloBase`** abstracto con:
  - `id` (UUIDv7)
  - `capturado_en` — hora del dispositivo (hora real de la falla)
  - `recibido_en` — hora del servidor
  - `actualizado_en`
  - `creado_por` / `actualizado_por`
  - `archivado_en`
- **`USE_TZ = True`:** almacenar en UTC y mostrar en `America/Bogota`.
- **FKs de negocio con `PROTECT`**; sin cascadas.
- **Enums con `TextChoices` + `CheckConstraint`** (sin `ENUM` nativo de
  PostgreSQL).
- **Índices por alcance** (`cliente`, `contrato`, `campo`, fechas y estados)
  para el filtrado de `visible_to` (ADR-0009).
- **Semilla idempotente** con la taxonomía **ISO 14224** (Pl.IGM.01-03) como
  base del aviso; el catálogo se valida con el TO-BE.
- **Replicación lógica** activada en PostgreSQL 18 desde el Módulo 0: la
  necesita PowerSync si el spike lo elige y no afecta a las escrituras de la
  aplicación.

### Mecanismos genéricos para el TO-BE

- **Tipos de documento como datos**, con campos exigidos por tipo.
- **Árbol genérico** de ubicaciones y equipos, de profundidad variable.
- **Código externo por contrato:** el número SAP es del cliente y se guarda
  como referencia; el CMMS mantiene su propia numeración (ADR-0013).

## Alternativas descartadas

- **`BigAutoField`:** no se puede generar en el dispositivo sin servidor.
- **Solo `created_at` del servidor:** pierde la hora real de la falla; no sirve
  para MTBF/MTTR.
- **Borrado en cascada (`CASCADE`):** borrar un cliente/contrato/equipo
  arrastraría órdenes e historial; se usa `PROTECT` y archivado.
- **`ENUM` nativo de PostgreSQL:** migraciones incómodas; se prefieren
  `TextChoices` + `CheckConstraint`.

## Consecuencias

- La sincronización debe preservar `capturado_en` del dispositivo y asignar
  `recibido_en` en el servidor.
- El archivado (`archivado_en`) reemplaza el borrado de maestros con
  historial.
- El modelo de negocio (tablas, campos, relaciones, estados) sigue diferido al
  TO-BE (ADR-0004); las recomendaciones restantes del Tema 5 (nombres en
  español `snake_case`, `DecimalField`, `JSONField` solo para extras,
  `makemigrations --check` en CI, `seed_dev` idempotente, sin RLS en el
  Módulo 0, full-text/extensiones diferidas) se ratifican al modelar el TO-BE.

## Decisiones relacionadas

ADR-0004 (base de datos y ORM), ADR-0008 (auditoría), ADR-0009 (alcance),
ADR-0010 (local-first y sincronización), ADR-0013 (numeración), ADR-0014
(núcleo tipo Odoo).
