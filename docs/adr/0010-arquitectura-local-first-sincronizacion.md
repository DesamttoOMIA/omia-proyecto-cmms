# ADR-0010 · Arquitectura local-first, sincronización y spike

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 1, 2, 6
- **Fuente:** [Respuesta de @gajhomia · Temas 1 y 2](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20455706), [Plan · Spike de 2 semanas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456324), [respuesta a las 8 preguntas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Temas 1 y 2](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464599), [respuesta · Spike](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464597) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

La señal en los campos es pésima y las oficinas de campo también tienen señal
intermitente. Los usuarios tienen Android e iPhone, corporativos y personales.
Pasar más adelante de pantallas dibujadas en el servidor a pantallas dibujadas
en el dispositivo obligaría a reescribir toda la interfaz, que es la decisión
de base más cara de revertir. Cerca del 80% del costo de trabajar sin señal
(base local, cola de envíos, API que no duplique, conflictos, fotos) es el
mismo sea cual sea el frontend.

## Decisión

### Arquitectura local-first desde la Entrega 1

- **Django es la autoridad:** modelos, reglas de negocio, permisos, auditoría y
  reportes PDF. **Las escrituras siempre pasan por la API de Django** y se
  validan allá. Nunca se confía en el dispositivo.
- **Una sola app cliente** (React; ADR-0011) que dibuja las pantallas en el
  dispositivo y lee/escribe una **base SQLite local**.
- **PostgreSQL es la fuente oficial** (ADR-0004); el dispositivo tiene una
  copia parcial según el alcance del usuario (ADR-0009).
- Un **motor de sincronización** baja datos al dispositivo. Las escrituras
  capturadas sin señal se encolan localmente y se revalidan al subir.
- **Tres niveles de trabajo sin señal:**

  | Nivel | Qué pasa sin señal | Ejemplos |
  |---|---|---|
  | Requiere conexión | Avisa "requiere conexión" | Aprobar, convertir en OT, cerrar, firmar, administrar |
  | Consulta sin señal | Muestra lo descargado | Activos del campo, avisos/OT del usuario, historial del equipo |
  | Captura sin señal | Guarda local y sincroniza al volver la señal | Crear aviso con fotos, registrar ejecución, notas |

- **Seguridad offline:** no se sincroniza lo que el rol no debe ver (por
  ejemplo, costos para técnicos); la sesión de 2 semanas renovables aplica sin
  conexión y se renueva al conectarse; cerrar sesión borra la base local; la
  revocación de acceso elimina los datos en la siguiente sincronización; toda
  escritura capturada sin señal se revalida al subir (ADR-0006).

### Sincronización y distribución

- **Sincronización:** PowerSync autoalojado (edición Open) **o** sincronización
  propia; lo decide el spike. El backend sigue siendo la autoridad y las
  reglas de qué baja cada usuario encajan con `AccesoUsuario` (ADR-0009).
- **Replicación lógica** activada en PostgreSQL 18 desde el Módulo 0
  (ADR-0015); es requisito de PowerSync si se adopta.
- **Distribución:** PWA instalable primero (`vite-plugin-pwa`); si el spike lo
  exige (sobre todo en iPhone), se empaqueta la misma app con **Capacitor**
  como app nativa, sin reescribir. Si se elige Capacitor, el login Entra ID
  usa OIDC + PKCE en el navegador del sistema (ADR-0005).
- **Autenticación del sincronizador y app nativa:** la sesión con cookie sirve
  para la API desde la PWA; el servicio de sincronización (si es PowerSync) y
  la app nativa se autentican con un **JWT de corta duración emitido por
  Django**, no con cookie. El spike confirma el mecanismo (ADR-0012).
- **Numeración provisional:** el dispositivo muestra un número provisional que
  se reemplaza por el número oficial al sincronizar (ADR-0013).

### Spike de 2 semanas (Sprint 0)

- **Objetivo:** validar la arquitectura local-first en condiciones reales antes
  de construir módulos.
- **Alcance (flujo del aviso de punta a punta):**
  1. Bajar al dispositivo los activos de un campo.
  2. Crear un aviso con foto sin señal.
  3. Sincronizar al volver la señal.
  4. Ver el aviso en el chatter del activo desde el PC del supervisor.
- **Dispositivos:** al menos un Android y un iPhone, corporativo y personal.
- **Condiciones:** en Turpial o simulando señal intermitente.
- **Criterios de éxito:**
  - Ningún aviso se pierde ni se duplica tras varias horas sin señal y cortes
    repetidos.
  - El iPhone conserva los datos locales tras cerrar la app y reiniciar el
    teléfono.
  - Al volver la señal, el aviso aparece en el PC del supervisor sin
    intervención manual.
  - El equipo se siente cómodo construyendo pantallas en React.
- **Decisiones que salen del spike:** PowerSync o sincronización propia; PWA o
  Capacitor.
- **En paralelo (no depende del spike):** Django, `ModeloBase`,
  `AccesoUsuario`, Entra ID, auditoría y CI.

## Alternativas descartadas

- **Todo HTMX:** necesita el servidor en cada interacción; no funciona con
  señal intermitente.
- **HTMX para oficina + JavaScript solo para campo:** como las oficinas de
  campo también tienen señal intermitente, terminaría en dos interfaces
  grandes en dos tecnologías.
- **PWA offline en fases posteriores:** reescribir las pantallas más adelante
  es la decisión más cara de revertir.
- **Motor de vistas propio tipo OWL de Odoo / OWL directo / Odoo Community:**
  meses de construcción o falta de ecosistema; Odoo Community no está
  disponible por ahora.

## Consecuencias

- El Módulo 0 crece: suma API (ADR-0012), autenticación de API, sincronización,
  esquema local y manejo de conflictos; el spike debe ir primero para validar
  iPhone/Android reales antes de comprometer todo.
- El equipo necesita comodidad con React + TypeScript (ADR-0011).
- Las escrituras siempre se revalidan en el servidor; la app cliente no es
  fuente de verdad.
- Los celulares personales se rigen por los lineamientos mínimos de ADR-0006
  mientras IT de OMIA responde la política formal.

## Decisiones relacionadas

ADR-0001 (arquitectura), ADR-0005 (identidad), ADR-0006 (sesiones y acceso),
ADR-0009 (alcance), ADR-0011 (frontend), ADR-0012 (API y tokens), ADR-0013
(numeración), ADR-0014 (núcleo tipo Odoo), ADR-0015 (modelo base y
replicación lógica).
