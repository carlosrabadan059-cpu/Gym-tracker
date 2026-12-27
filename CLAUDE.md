# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev        # Start dev server (Vite) — port 5173
npm run build      # Production build
npm run lint       # ESLint
npm run preview    # Preview production build
npm run browse     # Headless browser driver (screenshots, clicks, console errors)
npm test           # Vitest (una pasada)
npm run test:watch # Vitest en modo watch
```

### Tests

Vitest, configurado en el bloque `test` de [vite.config.js](vite.config.js). Los tests viven junto al código que cubren (`src/**/*.test.js`).

- El entorno por defecto es `node` porque lo cubierto hasta ahora son funciones puras. Un test de componente debe pedir DOM con `// @vitest-environment jsdom` en la primera línea.
- Los scripts fuerzan `TZ=UTC`: buena parte de la lógica de fechas (inicio de semana, "hoy", caducidad semanal) depende de la zona horaria local, y sin fijarla los tests fallarían según la máquina.
- `src/lib/utils.js` importa el cliente de Supabase en tiempo de import; para testearlo hay que mockear el módulo (`vi.mock('./supabase', ...)`) antes de importarlo.

Cubierto: `constants.js`, `exerciseUtils.js`, `routineUtils.js` y las funciones puras de `utils.js`. Sin cubrir: la capa de datos de Supabase, la lógica de estadísticas (aún dentro de `StatisticsView.jsx`) y los componentes.

**Definición de semana unificada (2026-09-15): lunes.** `getWeekStart` vive en [utils.js](src/lib/utils.js) como única fuente de verdad — `loadCompletedRoutines` (utils.js), `TrainingView` ([OtherViews.jsx](src/views/OtherViews.jsx)) y `StatisticsView.jsx` la importan de ahí en vez de calcularla cada uno por su cuenta. Dashboard y Estadísticas cuentan ahora la misma semana. Cualquier lógica semanal nueva debe importar `getWeekStart`, no reimplementarla.

**`.env.local` is required to run the app at all.** `src/lib/supabase.js` calls
`createClient()` at module import with `VITE_SUPABASE_URL` /
`VITE_SUPABASE_ANON_KEY`. If they're missing, `createClient` throws before React
mounts and the page renders **completely blank with no error** — the most
confusing failure mode in this repo. See [README.md](README.md).

To run and drive the app (screenshots, checking a change works), use the
`run-rutinex` skill — it has the full startup sequence and the gotchas.

## Architecture Overview

**Gym Tracker** is a mobile-first React 19 PWA with Supabase (PostgreSQL) as the backend. The UI is entirely in Spanish.

### Routing

There is **no React Router**. Navigation is purely state-based inside [GymTrackerApp.jsx](src/GymTrackerApp.jsx): a `view` string controls which view renders. Trainer-specific views (`trainer`, `trainer_clients`, `trainer_client_profile`, `trainer_assign_routine`, `trainer_library`) are gated by checking `profile.role` against `TRAINER_ROLES = ['trainer', 'admin']`.

### Auth & Profile

[AuthContext.jsx](src/context/AuthContext.jsx) manages two objects: `user` (Supabase auth) and `profile` (row in `profiles` table). On first login the profile is created; subsequent logins fetch it. There's a one-time migration path that moves old localStorage data to Supabase.

### Data Layer

- [src/lib/supabase.js](src/lib/supabase.js) — Supabase client (anon key hardcoded; use env vars if extracting for production)
- [src/lib/utils.js](src/lib/utils.js) — Core workout helpers: `saveWorkoutLog`, `loadCompletedRoutines`, `loadLastExerciseLog`
- [src/lib/routineUtils.js](src/lib/routineUtils.js) — MET-based calorie calculations, routine icon mapping
- [src/data/routines.js](src/data/routines.js) — Static routine/exercise definitions (Day 1–4)

Workout completion data lives in the `workout_logs` Supabase table (JSONB `logs` field). The dashboard reads weekly completion state from there, not from localStorage.

### Key Supabase Tables

| Table | Purpose |
|-------|---------|
| `workout_logs` | Per-session exercise logs (user_id, routine_id, date, logs JSONB) |
| `profiles` | User data + `role` field for trainer gating |
| `exercises` | Exercise library |
| `assigned_routines` | Trainer → client routine assignments. `sent_at` nulo = borrador: la RLS se lo oculta al cliente |
| `notifications` | Real-time notifications (Supabase Realtime subscription in [NotificationsContext.jsx](src/context/NotificationsContext.jsx)) |

SQL migrations are in [supabase/migrations/](supabase/migrations/).

**RLS: una policy de `profiles` no puede consultar `profiles`.** Postgres lo rechaza con `infinite recursion detected in policy for relation "profiles"` y rompe toda escritura del perfil (pasó con el `with check` de update, arreglado en `20260917_fix_profiles_update_policy_recursion.sql`). La protección del rol vive solo en el trigger `prevent_role_escalation` (solo un admin cambia roles). Si una policy necesita el rol del usuario, usar una función `security definer` como `is_trainer()`.

### Producción real — no tocar los datos de Carlos

**Carlos** (`user_id 0c561e91-…`, el propio dueño del proyecto) es el **único
usuario en producción real**. `admin@gymtracker.com` es la cuenta de
entrenador de prueba y su único cliente es Carlos.

No modificar nunca sus filas de `exercises` ni sus datos de entreno
(`workout_logs`). Migraciones que solo añaden columnas nullable: OK. Drives
de verificación (Playwright/`npm run browse`): solo navegar y capturar,
nunca pulsar Guardar/Asignar/Terminar sobre su cuenta. No dejar datos de
prueba en `workout_logs` de ningún usuario.

**`workout_logs.logs` guarda cada serie por el id de la fila de `exercises`**,
no por nombre ni por `catalog_id`. Borrar las filas de `exercises` de una
rutina usada deja el historial y las estadísticas sin saber a qué ejercicio
pertenece cada peso. Por eso desasignar conserva la rutina si tiene entrenos
(`deleteClientRoutineCopy`).

### Views Structure

```
src/views/
├── DashboardView.jsx        # Weekly completion badges, pull-to-refresh
├── ChatView.jsx             # AI chat (markdown via react-markdown + remark-gfm)
├── StatisticsView.jsx       # Progress charts (Recharts)
├── OtherViews.jsx           # TrainingView (active workout logger), ProgressView
├── profile/                 # Settings, edit profile, notifications, privacy, help
└── trainer/                 # Multi-client management, routine assigner, exercise library
```

### Styling

Tailwind CSS with CSS variables for theming (light/dark). Theme state is in [ThemeContext.jsx](src/context/ThemeContext.jsx) and persisted to localStorage. Variables are defined in [src/index.css](src/index.css).

### PWA / Mobile Specifics

- Service worker registered in [src/main.jsx](src/main.jsx) for background timer notifications
- iOS-specific handling: shake-to-undo prevention, safe area insets, mobile viewport meta
- Pull-to-refresh on Dashboard is implemented with custom touch event handlers

### App de Apple Watch (nativo)

`ios/App/RutinexWatch Watch App/` es un target watchOS propio, dentro del
mismo proyecto de Xcode. Arranca el entreno en el reloj
(`HKWorkoutSession` + `HKLiveWorkoutBuilder`), y mientras dura:

- vibra al acabar el descanso, aunque el iPhone esté desbloqueado — iOS solo
  reenvía notificaciones al Watch con el iPhone bloqueado;
- manda el pulso al iPhone, que así coincide con el del reloj.

El canal con el iPhone es WatchConnectivity, a través del plugin local
`ios/App/App/WatchBridgePlugin.swift` y de [src/lib/watchBridge.js](src/lib/watchBridge.js).
`restNotification.js` lo intenta primero y solo programa la notificación
local si el Watch no confirma. `appleHealth.getLiveHeartRate` prefiere la
muestra del Watch y cae a HealthKit si no la hay.

Si el Watch no tiene una sesión de fuerza en marcha, `TrainingView` avisa con un
banner (`isWatchMissingStrength` -> `strengthStatus` -> mensaje `status`).

**La conexión en vivo se corta a ratos** (`isReachable` cae cada pocos segundos
algunos días, con la fuerza en marcha). Sin conexión, el estado de fuerza se lee
del `applicationContext` que publica el Watch y los descansos van por
`transferUserInfo`. Cada lado deja un registro (`watchbridge.log` en el iPhone,
`eventos.log` en el Watch) que se lee con `xcrun devicectl device copy from`.
Ver la sección "Conexión intermitente" del spec.

Cardio y fuerza son entrenos separados en el reloj, cada uno con su
Terminar. **El botón "+" del Watch no vale**: junta los dos en un solo
`HKWorkout` de un solo tipo, y el plugin de Health no lee los tramos. Al
terminar la sesión, `TrainingView` lee de Health el cardio y las kcal de
fuerza; por eso en nativo ya no se pregunta por el cardio al empezar.

Ver [docs/superpowers/specs/2026-09-17-app-watch-design.md](docs/superpowers/specs/2026-09-17-app-watch-design.md).

## Product planning

Live plans live in `docs/`, versioned:

- [docs/plan-apple-health-integration.md](docs/plan-apple-health-integration.md) — **v2**: Apple Health/Watch via Capacitor + HealthKit, cardio/strength detection, Live Activity. UI already decided (prototyped).
- [docs/plan-gym-app-features.md](docs/plan-gym-app-features.md) — **v3**: plate calculator, 1RM + PR alerts, RPE/RIR, supersets, muscle recovery map.
- [docs/plan-trainer-improvements.md](docs/plan-trainer-improvements.md) — trainer side: full prescription (weight, rest, tempo, RIR, notes), scheduling, adherence tracking.
- [docs/handoff-2026-10-08.md](docs/handoff-2026-10-08.md) — hasta el 2026-10-13: programa imprimible, pirámides, borradores, plantillas y duración del mesociclo, en web y en el iPhone/Watch.
- [docs/handoff-2026-10-16.md](docs/handoff-2026-10-16.md) — hasta el 2026-10-26: aviso de Watch sin fuerza, imágenes del catálogo, cabeceras en iPad, web en Dokploy, arranque sin conexión, cómo desplegar en iPhone y Watch.
- [docs/handoff-2026-11-03.md](docs/handoff-2026-11-03.md) — hasta el 2026-11-04: revisión de entrenos, entreno pasado con fecha de hoy, datos corregidos, precarga del peso de la última vez, firma y aviso en el calendario.
- [docs/handoff-2026-12-03.md](docs/handoff-2026-12-03.md) — **estado actual** (hasta el 2026-12-27): firma, descansos del Watch, iPhone 18 Pro y Dynamic Island.
- [docs/remote-control.md](docs/remote-control.md) — manejar sesiones de Claude Code de varios proyectos desde el móvil (Remote Control, `tmux`).
- [docs/plan-v4-premium.md](docs/plan-v4-premium.md) — **v4, proposal, not started**: premium plan (payments infra, readiness, full Watch, volume per muscle) and Pro for trainers (per-client tiers, weekly check-ins, churn risk).

## UI prototypes

Throwaway UI prototypes use a **standalone harness** so they run without a
Supabase login: `prototype-<name>.html` at the repo root + a
`src/prototype-<name>-main.jsx` entry that mounts only the component with mock
data. Open at `http://localhost:5173/prototype-<name>.html`.

Finished prototypes are kept on throwaway branches, not `main`:
`prototype/statistics-health-ui`, `prototype/logging-ui`,
`prototype/printable-program`, `prototype/reps-por-serie`,
`prototype/borrador-plantillas`, `prototype/prefill-last-weights`. Each has a `NOTES.md` with the verdict.

## Agent skills

### Running the app

`run-rutinex` — start the dev server and drive it in a browser. Covers the
`.env.local` requirement, the standalone prototype harnesses, and the known
gotchas (`npm run build` dirties the tracked `public/version.json`, macOS has no
`timeout`, playwright is pinned).

### Legacy skill copies

`.agents/skills/prototype-legacy` and `.agents/skills/tdd-legacy` are older
vendored copies of skills the `mattpocock-skills` plugin already provides. They
were renamed because the bare names collided with the maintained plugin
versions. Prefer `mattpocock-skills:prototype` and `mattpocock-skills:tdd`.

### Issue tracker

Issues tracked in GitHub Issues (`gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default label vocabulary (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context — one `CONTEXT.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.

Piensa antes de actuar. Lee los archivos antes de escribir código.

Edita solo lo que cambia, no reescribas archivos enteros.

No releas archivos que ya hayas leído salvo que hayan cambiado.

No repitas código sin cambios en tus respuestas.

Sin preámbulos, sin resúmenes al final, sin explicar lo obvio.

Testea antes de dar por terminado.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
