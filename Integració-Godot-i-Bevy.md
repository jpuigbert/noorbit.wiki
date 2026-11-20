# Integració Godot i Bevy

Des de la **0.71.13**, **Godot 4** i **Bevy (Rust)** són motors de primera classe a
NoOrbit: es detecten, s'instal·len, s'editen i **la IA els pilota com Blender i Unreal**.

## Detecció automàtica

| Motor | Què es detecta | On |
|---|---|---|
| **Godot 4** | un fitxer `project.godot` | a l'arrel del projecte o un nivell més avall |
| **Bevy** | un `Cargo.toml` amb la dependència `bevy` | a l'arrel del projecte o un nivell més avall |

El **binari** es localitza automàticament:

- Godot: `/Applications/Godot.app`, Homebrew (`/opt/homebrew/bin`, `/usr/local/bin`) i el
  `PATH` del sistema.
- Bevy: `cargo` a `~/.cargo/bin` i al `PATH` — les apps llançades des del Finder **no**
  tenen el `PATH` de la shell, això que es busca explícitament.

Si el motor no hi és, NoOrbit **no falla**: la IA rep un missatge clar i pot continuar
amb la resta de feines.

## Directrius: la IA hi treballa de veritat

Les directrius s'escriuen al xat (o al *prompt* de la Jam) i l'**execució torna al
model**, amb la sortida i els errors reals.

### `@godot:`

```text
@godot: import                 # reimporta tots els assets del projecte (headless)
@godot: run                    # arrenca l'escena principal (run/main_scene)
@godot: run scenes/main.tscn   # arrenca una escena concreta
@godot: script res://scripts/player.gd   # executa un script GDScript
@godot: version                # versió del binari de Godot
```

S'executa **headless** (`godot --headless --path <projecte> …`): el motor real, sense
finestra. Si el GDScript té errors, l'error torna al model, que el pot corregir.

### `@bevy:`

```text
@bevy: check      # cargo check
@bevy: build      # cargo build --release
@bevy: run        # cargo run
@bevy: test       # cargo test
@bevy: clippy     # cargo clippy
```

Es compila i s'executa dins del directori del `Cargo.toml`.

### `@import:` — el pont d'actits (Blender → motor)

La IA **exporta** el que crea en Blender a `EngineWork/Exports/` i, quan ho decideix,
l'importa al motor:

```text
@import: model.glb             # al motor detectat
@import: godot model.glb       # forçant el destí
@import: bevy model.glb
@import: unreal model.glb
```

On aterra l'actiu a cada motor:

| Motor | Destí | Què fa |
|---|---|---|
| **Godot** | `assets/` + `scenes/<nom>.tscn` | copia el fitxer, crea l'escena que l'instancia i reimporta en headless |
| **Bevy** | `assets/` | copia el fitxer; el codi Rust el llegeix amb `asset_server.load("…glb")` |
| **Unreal** | `/Game/Imports` | import real via la **Remote Control API**, que **verifica** que l'actiu s'ha creat |

**No s'importa res automàticament**: sense la directriu `@import:` no es mou cap fitxer.
El moment d'importar el decideix la IA.

La ruta pot ser:

- **absoluta** (`/Users/…/EngineWork/Exports/model.glb`),
- **relativa al projecte** (`EngineWork/Exports/model.glb`),
- dins de `EngineWork/Exports/` (`model.glb`), o
- el **nom sencer** de l'exportació més recent.

Si no hi ha motor detectat o no existeix l'actiu, el missatge diu **exactament què fer**.

## Obre el projecte al motor

Al panell **Jam** hi ha el botó **«Obre al motor»**:

- **Godot** → obre l'editor de Godot al projecte.
- **Bevy** → obre el Terminal amb `cargo run`.
- **Unreal** → obre l'editor d'Unreal (activant abans els plugins del pont).

## Instal·lació opcional

Godot 4 i Rust (per a Bevy) són passos **opcionals** de l'assistent d'entorn
(**SetupCheckModal**), com Unreal: un clic obre la descàrrega oficial **ja filtrada pel
sistema operatiu** (macOS / Windows / Linux) i NoOrbit els detecta sol quan l'usuari els
instal·la. La finestra **no s'obre sola** per això: són eines, no requisits.

## A la Jam

«🎮 Godot 4» i «🦀 Bevy (Rust)» són **motors triables** al panell Jam i al diàleg de
nou projecte. El *planner* coneix Bevy com a **«Rust + ECS»** (i no com a «bevy» a
secas) perquè el model escrigui codi compatible amb l'ecosistema real.

> ⚠️ **Protecció del repositori**: el directori `target/` (la compilació de Rust) s'exclou
> a `.git/info/exclude` abans de cada Jam. sense això, el `git add -A` de l'agent
> commitejava centenars de MB i el `git clean -fd` esborraria la compilació sencera entre
> tasques.

## Fitxers clau

- `apps/desktop/src-tauri/src/godot/mod.rs` — detecció, versió, importació i reimport.
- `apps/desktop/src-tauri/src/bevy/mod.rs` — detecció, estat i importació.
- `apps/desktop/src-tauri/src/engine_tools.rs` — les directrius `@godot:`, `@bevy:` i
  `@import:` (i el manual que veu la IA).
- `apps/desktop/src-tauri/src/engine_bridge.rs` — el pont d'actius (`split_spec`,
  `resolve_asset`, `import_into`).
- `apps/desktop/src-tauri/src/engine_open.rs` — detecció del motor i `open_project_in_engine`.
- `crates/noorbit-blender-import/` — crea la escena `.tscn` a partir d'un `.glb`
  (el mateix patró que `godot::import_asset`).