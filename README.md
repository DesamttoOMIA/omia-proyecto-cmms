# omia-proyecto-cmms

Sistema de gestión de mantenimiento (CMMS) de OMIA.

## Estado

Proyecto en fase inicial: se está definiendo la base del **Módulo 0** en la
[discusión #11](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11).
Las decisiones técnicas acordadas están en [docs/adr/](docs/adr/README.md).

## Flujo de trabajo

- `dev` es la rama de integración y la rama por defecto. Todo PR de trabajo
  apunta a `dev`.
- `main` es producción. Solo recibe PRs de `dev` y únicamente el owner puede
  promoverlos.
- Cada PR requiere al menos una revisión del otro colaborador.

Ver [CONTRIBUTING.md](CONTRIBUTING.md) para el detalle de ramas, commits,
revisión y merges.

## Decisiones de arquitectura

Las decisiones técnicas acordadas están versionadas en
[docs/adr/](docs/adr/README.md). La deliberación y las propuestas aún abiertas
se llevan en la [discusión #11](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11).

## Seguridad

No publiques vulnerabilidades en issues. Consulta [SECURITY.md](SECURITY.md).

## Licencia

GNU Affero General Public License v3.0 (AGPL-3.0). Ver [LICENSE](LICENSE).
