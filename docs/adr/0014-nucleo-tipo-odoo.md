# ADR-0014 · Núcleo tipo Odoo del Módulo 0

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 1
- **Fuente:** [Propuesta nueva · Núcleo tipo Odoo](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456293), [respuesta · Núcleo tipo Odoo](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464596) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

Odoo 19 tiene módulos de negocio muy delgados porque su framework resuelve
patrones comunes: chatter, motor de estados, secuencias, actividades, permisos,
módulos activables y datos iniciales. El Módulo 0 debe construir **los patrones
de Odoo, no su framework**, para que el TO-BE configure el negocio sin
reconstruir el cimiento.

## Decisión

**Principio:** la base no decide el negocio, lo hace posible. Los tipos de
aviso, estados exactos y quién aprueba salen del TO-BE y se configuran sobre
estos mecanismos.

Piezas del Módulo 0:

1. **`ModeloBase`** — ver ADR-0015.
2. **Chatter** (`mail.thread`): línea de tiempo por registro con notas, fotos
   y cambios rastreados. **Solo agrega, nunca edita**, así no genera conflictos
   sin señal. Convive con `django-simple-history` (auditoría técnica,
   ADR-0008).
3. **Motor de flujos** (barra de estados / `maintenance.stage`): cada documento
   declara estados, transiciones, permiso requerido y **campos exigidos por
   estado** en un solo lugar. Las transiciones **de campo** funcionan sin
   conexión; las transiciones **de autoridad** requieren conexión. El
   dispositivo propone y el servidor decide.
4. **Secuencias** (`ir.sequence`): número provisional en el dispositivo y
   número oficial por contrato en el servidor, con el formato y las reglas de
   ADR-0013.
5. **Actividades** (`mail.activity`): "Mis pendientes" por usuario.
6. **Permisos** (`ir.model.access` + `ir.rule`): roles configurables como
   datos, permisos de acción por transición y reglas por modelo (ADR-0006,
   ADR-0009).
7. **Módulos activables por contrato:** todos instalados; cada contrato activa
   los suyos.
8. **Kit de componentes:** sin motor genérico de vistas; componentes
   reutilizables de lista, formulario, kanban, chatter y barra de estados
   (ADR-0011).
9. **Datos iniciales:** comandos idempotentes (semilla ISO 14224 incluida,
   ADR-0015).

**Orden de construcción:** el spike valida primero el flujo del aviso de punta
a punta con chatter + motor de flujos + secuencias + sincronización (ADR-0010);
después se completa el resto del núcleo.

## Alternativas descartadas

- **Adoptar Odoo como framework (OWL, XML de vistas):** Odoo Community no está
  disponible por ahora y OWL casi no tiene ecosistema fuera de Odoo.
- **Motor de vistas genérico propio:** meses de construcción antes de mostrar
  algo; se prefieren componentes reutilizables.
- **Modelar estados y tipos de aviso fijos en código:** el TO-BE aún no los
  define; se configuran como datos.

## Consecuencias

- El Módulo 0 entrega patrones reutilizables que los módulos de negocio
  configuran, no un CMMS terminado.
- Los estados, transiciones, roles y tipos de documento se definen en el TO-BE
  y se cargan como datos.
- El motor de flujos debe distinguir transiciones offline (de campo) de las
  que exigen conexión (de autoridad) y registrar quién las ejecutó.
- El chatter append-only y las actividades se apoyan en `ModeloBase` y en el
  alcance de `AccesoUsuario`.

## Decisiones relacionadas

ADR-0006 (permisos), ADR-0008 (auditoría), ADR-0009 (alcance), ADR-0010
(local-first y spike), ADR-0011 (kit de componentes), ADR-0012 (API y
tokens), ADR-0013 (numeración), ADR-0015 (modelo base y datos iniciales).
