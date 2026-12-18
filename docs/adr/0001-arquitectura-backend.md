# ADR-0001 · Arquitectura del backend

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 1, 12
- **Fuente:** [Propuesta Temas 1, 2 y 12](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20401788), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

OMIA SAS necesita un CMMS para una sola organización que presta mantenimiento
a varios clientes finales en distintos campos bajo contratos. El equipo es de
dos personas y el dominio de negocio aún no está cerrado. La visibilidad de
los datos depende del rol y del alcance del usuario, y las reglas de negocio
no deben duplicarse entre interfaces.

## Decisión

- **Django como autoridad del sistema:** modelos, reglas de negocio, permisos,
  auditoría y generación de reportes PDF viven en el backend.
- **Monolito modular:** apps de Django por dominio (`core`, `usuarios`,
  `organizacion`, `accesos`; los módulos de negocio se confirman con el
  alcance del TO-BE).
- **Capas por app:** endpoints/vistas delgadas → `services` (escritura, lógica
  de negocio y validación de alcance) → `selectors`/`models` (lectura y ORM) →
  PostgreSQL.
- **PostgreSQL es la fuente oficial de los datos.**
- **Las escrituras siempre se validan en Django.** Nunca se confía en el
  cliente (navegador, dispositivo o integración externa).
- La lógica de negocio y el control de alcance viven en `services` y
  `selectors` para reutilizarlos desde cualquier interfaz sin duplicar reglas.

## Alternativas descartadas

- **Odoo Community / su framework (OWL):** Odoo Community no está disponible
  por ahora y OWL casi no tiene ecosistema fuera de Odoo. Se adoptan los
  patrones de Odoo, no su framework.
- **Lógica de negocio o de permisos en las vistas o en el cliente:** impide un
  punto único de enforcement y complica las pruebas y la auditoría.

## Consecuencias

- Ventajas: un único punto de validación de negocio y alcance; capas testeables;
  base clara para agregar interfaces (API, app cliente, tareas) sin duplicar
  lógica.
- Costos: disciplina de límites entre apps; toda escritura debe pasar por
  `services`.
- La interfaz local-first, el frontend y la API se deciden en ADR-0010,
  ADR-0011 y ADR-0012. El núcleo tipo Odoo se decide en ADR-0014.

## Decisiones relacionadas

ADR-0003 (estructura), ADR-0006 (sesiones y acceso), ADR-0009 (modelo de
acceso), ADR-0010 (local-first), ADR-0011 (frontend), ADR-0012 (API),
ADR-0014 (núcleo tipo Odoo), ADR-0015 (modelo base).
