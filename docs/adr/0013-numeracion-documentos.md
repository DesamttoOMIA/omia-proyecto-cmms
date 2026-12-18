# ADR-0013 · Numeración de documentos

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 1, 5
- **Fuente:** [Respuesta de @gajhomia · Plan · Spike](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456324), [respuesta a las 8 preguntas (pregunta 7)](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Núcleo tipo Odoo](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464596), [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022) y [detalle de numeración sin huecos](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

Los documentos de negocio (avisos, órdenes de trabajo, etc.) nacen en el
dispositivo sin señal y deben llevar una numeración legible, única, auditable
y por contrato. Las secuencias globales o generadas en el cliente pueden
colisionar o filtrar volumen. El número oficial debe poder asignarse aunque el
dispositivo haya estado horas o días sin conexión.

## Decisión

- **Formato:** `TIPO-CONTRATO-AÑO-CONSECUTIVO` (ejemplo:
  `AV-TUR-2026-00123`).
  - **TIPO:** código corto del tipo de documento (catálogo como datos: `AV`,
    `OT`, etc.; ADR-0014, ADR-0015).
  - **CONTRATO:** código corto único por contrato, configurable (ej. `TUR`).
  - **AÑO:** es el **año de aceptación en el servidor**, en hora de negocio
    `America/Bogota` (no la fecha de captura del dispositivo). Un documento
    capturado el 31/12 y sincronizado en enero toma número del año nuevo;
    `capturado_en` conserva la fecha real de captura (ADR-0015).
  - **CONSECUTIVO:** 5 dígitos, secuencia por `(tipo, contrato, año)` que
    reinicia cada año.
- **Sin huecos:** el número oficial se genera con bloqueo/transacción y **se
  asigna en la misma transacción en que el servidor acepta el registro**. Los
  reintentos de sincronización usan clave de idempotencia y no consumen un
  número nuevo.
- **Documento anulado:** si un documento se anula después, **conserva su número
  con estado `anulado`** (auditable); no se reutiliza el número.
- **Número provisional en el dispositivo:** el dispositivo muestra un número
  provisional claramente marcado que se reemplaza por el oficial cuando el
  servidor acepta el registro al sincronizar. El número oficial es único; la
  PK sigue siendo UUIDv7 (ADR-0015).
- Las pantallas y PDF deben dejar claro si se está mostrando un número
  provisional o el oficial.

## Alternativas descartadas

- **Usar el UUIDv7 como número visible:** único pero no legible ni útil para
  operación.
- **Consecutivo global por tipo:** filtra el volumen entre contratos y
  dificulta la referencia por contrato.
- **Número oficial generado en el dispositivo:** no puede garantizar unicidad
  ni ausencia de duplicados al sincronizar; se usa provisional + oficial.
- **Reasignar el número al anular:** rompe la trazabilidad y la auditoría.

## Consecuencias

- El servicio de numeración necesita bloqueo/transacción por
  `(tipo, contrato, año)` y clave de idempotencia en la API (ADR-0012).
- El documento debe soportar estado `anulado` en el motor de flujos
  (ADR-0014) conservando su número.
- Las pruebas deben cubrir concurrencia, reintentos, reinicio anual y
  anulación.

## Decisiones relacionadas

ADR-0012 (API e idempotencia), ADR-0014 (motor de flujos y secuencias),
ADR-0015 (UUIDv7 y `ModeloBase`).
