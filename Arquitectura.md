# Arquitectura

NoOrbit és un **monorepo** gestionat amb pnpm workspaces. Hi ha dos nivells:

```
noorbit/
├── apps/desktop/         ← l'única app (Tauri)
│   ├── src/              ← frontend React/TypeScript
│   ├── src-tauri/        ← backend Rust
│   └── package.json
├── blender-scripts/      ← add-on Python per Blender
├── unreal-scripts/      ← bootstrap per Unreal
├── scripts/              ← instal·ladors (install-unreal.sh)
└── tools/                ← eines de build (make-icons.mjs)
```

## Frontend (`apps/desktop/src/`)

| Directori | Contingut |
|---|---|
| `components/` | Panells i widgets (Agent, Mobile, Blender, Unreal, Editor, Sidebar, MenuBar, StatusBar, Settings, Skills, Experts, Plugins, Git, Terminal, Computer, Language, AI, Help, RightPanel…). |
| `stores/` | Stores **Zustand** amb persistència a `localStorage`: `agentStore`, `workspaceStore`, `previewStore`, `mobileStore`, `providerStore`, `expertStore`, `skillStore`, `aiStore`, `processStore`, `taskStore`, `terminalStore`, `unrealStore`, `blenderLiveStore`, `computerStore`, `activityStore`, `workspaceResultStore`, `uiStore`. |
| `i18n/` | Internacionalització basada en JSON (català com a idioma base a `locales/ca.json`). |
| `editor/` | Arrencada i API del Monaco. |
| `core/` | Client de tipus `unreal` i `blender`. |
| `help/manuals/` | Manuals en català per al panell **Help**. |
| `App.tsx` | Composició de l'layout general. |
| `theme.css` | Variables CSS del tema. |

## Backend (`apps/desktop/src-tauri/src/`)

| Mòdul | Rol |
|---|---|
| `commands/` | Comandos Tauri (fs, git, term, workspace, config, ai, api, computer, experts, plugins, skills, skills_store, system, preview, agent). |
| `agent/` | Loop de l'agent autònom, planificador i execució. |
| `ai/` | Proveïdors d'IA, streaming SSE (OpenAI + Anthropic), gestió de claus i models. |
| `api/` | Cliente HTTP i endpoints compartits. |
| `autonomous/` | Execució de tasques autònomes. |
| `blender/` | Client socket + `auto_connect.rs`. |
| `unreal/` | Client, builder, launcher, python, remote_control, commands. |
| `computer/` | Control d'escriptori remot. |
| `experts/` | Especialistes amb rol i model propis. |
| `lsp/` | Pont amb servidors LSP. |
| `plugins/` | Càrrega de plugins. |
| `skills/` | Skills builtin + instal·lades. |
| `mobile/` | **Android** (`android.rs`), **iOS** (`ios.rs`), comandaments (`commands.rs`), status (`mod.rs`). |
| `config.rs` | Configuració persistent. |
| `lib.rs` | Registre de comandaments i inicialització. |
| `main.rs` | Entry point. |

## Flux de dades clau

- **Streaming IA**: backend emet `ai://chunk` etiquetat per `sessionId`; `agentStore.appendStream` acumula al `stream` del xat i **crida `scheduleLiveMaterialize`** per escriure fitxers a disk **en viu** mentre el text arriba.
- **Progrés agent**: `agent://progress` per fases; `task://state` per tasques llargues.
- **Invoke**: comandaments Rust cridats des de TS via `invoke("name", { args })` de `@tauri-apps/api/core`.

## Persistència

- `localStorage` per a sessions d'usuari (xats, fitxer obert, recent workspace).
- Fitxers de configuració a `app_data_dir` de Tauri (JSON) per a providers i secrets.

## Integració amb el sistema

- `libc::setsid` per deslligar processos llargs (arrencar AVD, server MCP…).
- `which` per localitzar binaris del sistema (`adb`, `xcrun`, `git`, `blender`, `UnrealEditor-Cmd`).
- `base64` per screenshots en format PNG que es mostren a la UI.
