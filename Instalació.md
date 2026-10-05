# Instal·lació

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
pnpm tauri dev

# Build de producció:
pnpm tauri build
```

El binari resultant apareix a `apps/desktop/src-tauri/target/release/bundle/`.

## Primers arrencada

1. Obre o crea un projecte des de **File → Open Folder** o **New Project**.
2. Configura una IA a **Settings → Providers** (local Ollama / LM Studio, o remot OpenAI/Anthropic-compatible).
3. Obre el panell **Agent** (barra lateral) per xatejar amb la IA i generar fitxers.
4. Opcional: connecta **Blender** o **Unreal** des del panell dret (veure [[Integració-Blender]] i [[Integració-Unreal]]).

## Instal·lació per plataformes mòbils

Per a [[Desenvolupament-mòbil-natiu]] cal:

- **Android**: Android SDK (rutes reconegudes: `$ANDROID_HOME`, `$ANDROID_SDK_ROOT`, `~/Library/Android/sdk`, `~/Android/Sdk`, `%LOCALAPPDATA%\Android\Sdk`) i un AVD creat amb `avdmanager`.
- **iOS**: només a macOS. Requereix Xcode i simuladors (`xcrun simctl list devices`).
