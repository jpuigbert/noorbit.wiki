# Instal·lació

## Binaris precompilats (Releases)

L'**última versió (0.71.13-alpha)** i totes les anteriors són a <https://github.com/jpuigbert/noorbit/releases>. Cada release s'autocompila per a **macOS (universal Intel + Apple Silicon), Windows i Linux (deb/rpm/AppImage)** amb GitHub Actions.

| Sistema | Fitxer (0.71.13-alpha) | Instal·lació |
|---|---|---|
| macOS (universal, Intel + Apple Silicon) | `NoOrbit_0.71.13-alpha_universal.dmg` | Doble clic al DMG → **arrossega NoOrbit a Aplicacions** |
| Windows | `NoOrbit_0.71.13-alpha_x64-setup.exe` | Doble clic (instal·lador NSIS, usuari actual) |
| Linux deb / rpm / AppImage | `NoOrbit_0.71.13-alpha_amd64.deb` / `NoOrbit-0.71.13-alpha-1.x86_64.rpm` / `NoOrbit_0.71.13-alpha_amd64.AppImage` | `sudo apt install ./NoOrbit_…_amd64.deb` / `sudo rpm -i …` / `chmod +x` i doble clic |

- Les **versions velles no s'esborren mai**: la 0.5.0 completa és a <https://github.com/jpuigbert/noorbit/releases/tag/v0.5.0>.
- L'índex automàtic de **totes** les versions i els seus enllaços és l'asset **`versions.json`** de l'últim release.

## macOS — arrossegar i instal·lar (DMG universal)

El DMG universal conté la `.app` **signada ad-hoc** (`codesign --sign -`) i un accés directe a **Aplicacions**: obre'l, **arrossega NoOrbit a Aplicacions** i llestos. El mateix DMG serveix per a **Intel i Apple Silicon** (codi natiu d'ambdues arquitectures).

NoOrbit no està signada amb Developer ID ni notaritzada per Apple (requereix un compte de desenvolupador de 99 $/any). *Gatekeeper* pot bloquejar-la el primer cop. **No és un error**: és el comportament esperat. 3 maneres d'activar-la:

**Mètode 1 — Clic dret → Obre (recomanat)**
1. Obre el `.dmg` i arrossega **NoOrbit** a **Aplicacions**.
2. Al Finder: **clic dret** (o `Control`+clic) sobre **NoOrbit.app** → **Obre**.
3. Al diàleg *«No es pot verificar el desenvolupador»* prem **Obre**.
4. Només cal fer-ho un cop; després, doble clic normal.

**Mètode 2 — Configuració del Sistema** (si el clic dret no mostra el botó Obre)
1. Fes doble clic a NoOrbit (la refusarà; és normal).
2. **Configuració del Sistema → Privadesa i seguretat** → apartat **Seguretat**.
3. Hi apareixerà *«S'ha bloquejat NoOrbit.app perquè prové d'un desenvolupador no identificat»* → prem **Obre de totes maneres** i escriu la contrasenya.

**Mètode 3 — Terminal** (treu l'atribut de quarantena)
```bash
xattr -dr com.apple.quarantine /Applications/NoOrbit.app
```

**Si diu «NoOrbit està malmès i no es pot obrir»**: o bé la descàrrega s'ha tallat (torna-la a descarregar i compara el SHA-256 amb l'asset del Release), o bé has executat la app des del volum temporal del `.dmg` sense moure-la a Aplicacions primer.

**Apple Silicon (M1–M4)**: no cal res addicional — el DMG universal ja conté el codi natiu arm64; el bloqueig és el mateix Gatekeeper.

**Signatura futura**: el workflow de CI ja prepara els binaris; per eliminar aquests passos manuals només falta afegir-hi els secrets `APPLE_SIGNING_IDENTITY`, `APPLE_ID` i `APPLE_APP_SPECIFIC_PASSWORD` i activar `cargo sign` + notarització al build de macOS.

## Eines opcionals (motors de joc)

NoOrbit funciona **sense** cap d'aquestes eines; són **opcionals** i l'assistent
d'entorn les detecta i ofereix un clic per instal·lar-les:

| Eina | Per a què | Enllaç de descàrrega |
|---|---|---|
| **Godot 4** | projectes de Godot (`@godot:`) | <https://godotengine.org/download/> |
| **Rust (rustup)** | projectes Bevy (`@bevy:`) | <https://rustup.rs/> |
| **Blender** | models 3D i el pont d'actius | <https://www.blender.org/download/> |
| **Unreal Engine 5** | projectes Unreal (Remote Control API) | <https://www.unrealengine.com/download> |

La finestra **no s'obre sola** per aquests passos: només per a Ollama, que és l'única
cosa que la IA necessita per xatejar en local (i ni això: la **IA nativa** va dins el
binari).

## Requisits

- **Node.js** ≥ 20 i **pnpm** ≥ 9.
- **Rust** (toolchain estable) amb `cargo`.
- **Tauri 2** prerequisites segons el SO:
  - macOS: Xcode Command Line Tools.
  - Linux: `libwebkit2gtk-4.1-dev`, `build-essential`, `libssl-dev`, `libayatana-appindicator3-dev`, ` librsvg2-dev`.
  - Windows: Microsoft Visual Studio C++ Build Tools i WebView2 Runtime.

## Passos

```bash
git clone https://github.com/jpuigbert/noorbit.git
cd noorbit
pnpm install

# Desenvolupament (hot reload):
pnpm app:dev

# Build de producció (el paquet del SO on s'està executant):
pnpm app:build

# Paquets per plataforma:
pnpm app:build:mac:universal   # macOS: DMG universal (Intel + Apple Silicon)
pnpm app:build:mac:intel       # macOS: només Intel
pnpm app:build:mac:arm         # macOS: només Apple Silicon
pnpm app:build:deb             # Linux: .deb
pnpm app:build:linux           # Linux: .deb + .rpm + AppImage
pnpm app:build:win             # Windows: .exe (NSIS)
```

El binari resultant apareix a `apps/desktop/src-tauri/target/[<triple>]/release/bundle/`.

> ⚠️ Cada instal·lador s'ha de **construir des del seu sistema operatiu** (o en CI):
> des de macOS no es poden crear de forma fiable binaris `.deb` de Linux ni `.exe` de
> Windows, perquè enllacen biblioteques pròpies d'aquelles plataformes. El que sí es pot
> fer des d'un sol Mac és produir un **DMG universal** que funcioni tant en Mac Intel com
> en Apple Silicon.

## Primera arrencada

1. Obre o crea un projecte des de **File → Open Folder** o **New Project**.
2. **No cal configurar res per començar**: des de la 0.71.10 NoOrbit porta una **IA nativa integrada al binari** (matemàtiques, coneixement i conversa, sense GPU ni descàrregues) i el xat hi cau automàticament si no hi ha Ollama ni cap proveïdor en línia. Opcionalment, configura una IA a **Settings → Providers** (local Ollama / llama.cpp / LM Studio, o remot OpenAI/Anthropic-compatible).
3. Obre el panell **Agent** (barra lateral) per xatejar amb la IA i generar fitxers.
4. Opcional: connecta **Blender** o **Unreal** des del panell dret (veure [[Integració-Blender]] i [[Integració-Unreal]]), o **Godot 4** i **Bevy** (veure [[Integració-Godot-i-Bevy]]), o deixa que la IA treballi sola ([[Treball-autopilotat]]).

## Instal·lació per plataformes mòbils

Per a [[Desenvolupament-mòbil-natiu]] cal:

- **Android**: Android SDK (rutes reconegudes: `$ANDROID_HOME`, `$ANDROID_SDK_ROOT`, `~/Library/Android/sdk`, `~/Android/Sdk`, `%LOCALAPPDATA%\Android\Sdk`) i un AVD creat amb `avdmanager`.
- **iOS**: només a macOS. Requereix Xcode i simuladors (`xcrun simctl list devices`).
