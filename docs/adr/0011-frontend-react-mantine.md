# ADR-0011 · Frontend React + Mantine

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 2, 3
- **Fuente:** [Respuesta de @gajhomia · Temas 1 y 2](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706), [respuesta de @gajhomia · Tema 3](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456205), [respuesta a las 8 preguntas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Tema 3](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464601) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

La arquitectura local-first (ADR-0010) exige que las pantallas se dibujen en
el dispositivo y lean/escriban la base SQLite local. HTMX necesita el servidor
en cada interacción y no sirve para trabajo prolongado sin señal. Se necesita
un framework con ecosistema amplio, componentes móviles/escritorio y
integración madura con el sincronizador.

## Decisión

- **Framework y herramientas:** React + TypeScript + Vite.
- **Componentes y estilos:** **Mantine** (tema con la marca OMIA) + **TanStack
  Table** para tablas de oficina + **React Router** para navegación.
- **PWA:** `vite-plugin-pwa` (instalable primero); Capacitor solo si el spike
  lo exige (ADR-0010).
- **Pruebas:** Vitest (unitarias/componentes) + Playwright (e2e y flujos
  offline).
- **Se retiran:** HTMX, Alpine.js, Tailwind CSS y DaisyUI, junto con las
  librerías asociadas (FullCalendar, SortableJS, Chart.js) que se reemplazan
  por equivalentes de React cuando se necesiten.
- **Estructura** en `frontend/` (ADR-0003):
  - `src/nucleo/` — kit de componentes tipo Odoo (lista, formulario, kanban,
    chatter, barra de estados). **Sin motor genérico de vistas.**
  - `src/datos/` — `useAvisos()`, `useActivos()`, etc.; única puerta al
    sincronizador. Las pantallas **nunca** llaman al sincronizador directo.
  - `src/plataforma/` — almacenamiento, cámara y login; permite pasar a
    Capacitor sin tocar pantallas.
  - `src/modulos/` — activos, avisos, etc.
- `frontend/dist/` y `frontend/node_modules/` no se suben al repo.
- Si el spike elige Capacitor, el login Entra ID se hace con OIDC + PKCE en el
  navegador del sistema (ADR-0005).

## Alternativas descartadas

- **HTMX + Alpine + Tailwind + DaisyUI:** no funciona sin señal; se
  reemplaza por completo.
- **Vue + PrimeVue:** válido, pero integración con PowerSync en beta.
- **MUI:** estilo Material muy marcado y tablas avanzadas pagas.
- **Ant Design:** fuerte en escritorio, débil en celular.
- **shadcn/ui:** exige armar los componentes; Mantine ya los provee.
- **Motor de vistas genérico:** meses de construcción antes de mostrar algo.

## Consecuencias

- El repo incluye dos suites de pruebas (backend y frontend) y un build de
  frontend en CI/Docker.
- Mantener las pantallas aisladas del sincronizador y de Capacitor mediante
  `datos/` y `plataforma/` permite cambiar de motor o de empaquetado sin
  reescribir la interfaz.
- Hay que vigilar el rendimiento en celulares modestos y el tamaño del bundle.

## Decisiones relacionadas

ADR-0002 (stack), ADR-0003 (estructura), ADR-0010 (local-first), ADR-0012
(API).
