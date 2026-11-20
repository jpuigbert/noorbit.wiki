# NoOrbit

**NoOrbit** és una IDE escriptora nativa per a escriptori (macOS, Windows, Linux) construïda amb [Tauri 2](https://tauri.app) + [React](https://react.dev) + [Monaco](https://microsoft.github.io/monaco-editor/). Està pensada per a desenvolupadors que volen un entorn lleuger, amb assistència d'IA local o remota i integracions reals amb eines de creació (Blender, Unreal Engine), emuladors mòbils natius i un sistema d'extensions i skills.

Aquesta wiki documenta:

- [[Instalació]] — com baixar, compilar i executar NoOrbit.
- [[Funcionalitats]] — què pots fer amb l'aplicació.
- [[IA-en-NoOrbit]] — com funciona el xat amb IA, la materialització en viu i els reintents automàtics.
- [[Treball-autopilotat]] — Jam multi-dia, millora de WordPress i de qualsevol projecte: temps personalitzable, progrés i ETA, 100% autopilotat.
- [[Desenvolupament-mòbil-natiu]] — Android (Kotlin/Compose) i iOS (Swift/SwiftUI) amb emuladors.
- [[Integració-Blender]] — connexió en viu amb Blender i execució de scripts Python.
- [[Integració-Unreal]] — Remote Control, build, launcher i scripts Python.
- [[Integració-Godot-i-Bevy]] — Godot 4 i Bevy com a motors de primera classe + el pont d'actits (`@import:`) que porta els models de Blender al joc.
- [[Extensions]] — plugins, skills i MCP.
- [[Dreceres-de-teclat]] — tots els shortcuts.
- [[Arquitectura]] — mapa de mòduls i fitxers clau.
- [[Contribució]] — com col·laborar.

## Enllaços

- Codi font: <https://github.com/jpuigbert/noorbit>
- Releases i descàrregues: <https://github.com/jpuigbert/noorbit/releases>
- Llicència: MIT (veure `LICENSE` i `NOTICE`)

## Versions

| Versió | Novetats | Descàrrega |
|---|---|---|
| **0.71.13** (actual) | **Godot 4 i Bevy com a motors de primera classe**: es detecten, s'instal·len, s'editen i la IA els pilota igual que Blender i Unreal (`@godot:`, `@bevy:`, botó «Obre al motor»). **Pont d'actits**: el que la IA crea en Blender s'importa al motor quan la IA ho decideix (`@import:` → `assets/` + escena `.tscn` a Godot, `assets/` a Bevy, `/Game/Imports` a Unreal). La Jam **diu quina IA hi treballa** i **«Atura» atura de debò**. **Unreal en disc extern** (detecció a tot el sistema + triar la carpeta a mà). **Menú «Vídeo»** (la IA munta, es critica i renderitza). **Dictat al xat**. **ECC de sèrie** (328 skills + 72 especialistes). | [Release v0.71.13-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.13-alpha) |
| 0.71.11 | **Panells redimensionables i separables** a finestres pròpies (multi-pantalla), **Jam multi-dia** (fins a 7 dies) amb barra de progrés i ETA en viu, **temps personalitzable** (minuts/hores/dies) a la Jam i WordPress, i **treball autopilotat de QUALSEVOL projecte** (nou menú IA → Treball autopilotat): la IA millora sola el projecte durant el temps triat, sense tocar el PC. | [Release v0.71.11-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.11-alpha) |
| 0.71.10 | **IA nativa integrada al binari**: NoOrbit funciona NOMÉS INSTAL·LANT-LO (matemàtiques, coneixement i conversa sense baixar cap model ni GPU), fallback garantit sense Ollama ni tokens, cervell persistent que es reprograma en silenci amb IAs open-source; Blender amb ordres complexes multi-línia; Hugging Bay només mostra models realment descarregables. | [Release v0.71.10-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.10-alpha) |
| 0.71.9 | **Auditoria integral de fiabilitat**: seguretat del preview (token, CSRF, fora del workspace), verificació SHA-256 de les descàrregues, cua de models amb cancel·lació, verificació de skills externes abans d'instal·lar, `PanelErrorBoundary` per zona, CI amb portes de qualitat, selectors zustand fins i i18n complet. | [Release v0.71.9-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.9-alpha) |
| 0.71.8 | Hugging Bay amb **destí a triar** (disc extern/USB) des del modal; importació de codi web fiable (extracció directa a Rust, reintents i xarxa de seguretat per a pàgines sense `<pre><code>`). | [Release v0.71.8-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.8-alpha) |
| 0.71.7 | IA local **sense Ollama** (motor llama.cpp: instal·la'l amb un clic, engega els GGUF baixats i xateja-hi com un proveïdor local), cerca i descàrrega al mirror **Hugging Bay**, context **compactat** (no reduït: conserva l'objectiu, el pla i l'esquelet del codi i la IA continua a trossos), generació de codi fitxer a fitxer i Blender que s'entén a la primera. | [Release v0.71.7-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.7-alpha) |
| 0.71.6 | Aprenentatge local (la IA que aprèn de les altres IA) + dataset JSONL per entrenar el teu model; Ollama esdevé **opcional** (el xat cau a la IA en línia). | [Release v0.71.6-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.6-alpha) |
| 0.71.4 | Entorn auto-instal·lable (Ollama/Blender/ComfyUI es detecten i instal·len sols), Unreal Engine sempre connectable (plugins activats sols al `.uproject`, watchdog de connexió), model inicial per a usuaris nous (`qwen3:4b`, sense 404), Blender amb música/TTS/boca animada. | [Release v0.71.4-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.4-alpha) |
| 0.71.3 | Especialistes en DIRECTE (mini-chats per expert en temps real), execució per torns amb models locals + alliberament de RAM, rodet d'imatges en CPU per a Mac Intel (txt2img + img2img), CivitAI, IAs locals instal·lables, editors de vídeo, nudge d'imatges, Desfés/Refés, GLM-5.3-Flash al catàleg. | [Release v0.71.3-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.3-alpha) |
| 0.71.2 | Núvol d'equip: projecte connectat a Git (connecta 1 clic, Sincronitza + Auto cada 90 s) per editar-lo des de diversos dispositius. | [Release v0.71.2-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.2-alpha) |
| 0.71.0 | Integracions DINS de l'Agent (sub-pestanyes), franja viva «equip treballant», raonament de la IA en català automàtic. | [Release v0.71.0-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.71.0-alpha) |
| 0.70.0 | Monaco a demanda (arrencada molt més lleugera), −40% tokens, tema «Verd i daurat», servidor d'IA remot amb tutorial pas a pas. | [Release v0.70.0-alpha](https://github.com/jpuigbert/noorbit/releases/tag/v0.70.0-alpha) |
| 0.62 → 0.68 | Servidor d'IA remot (SFTP + API OpenAI-compatible), DeepInfer, diagnòstic pas a pas de serveis, gestió de RAM dels models, arrencada robusta amb `crash.log`. | [Releases](https://github.com/jpuigbert/noorbit/releases) |
| 0.6.0 | Navegador intern per a totes les IAs (directrius `NB\|…`, amb permís de l'usuari), extracció i integració del codi dels xats web, imatges al xat, catàleg d'IAs, generació d'imatges (ComfyUI/API), orquestrador legit d'IAs externes, proveïdors robustos (Venice `venice-uncensored`, normalització de claus, errors explicats). | [Release v0.6.0](https://github.com/jpuigbert/noorbit/releases/tag/v0.6.0) |
| 0.5.0 | Editor Monaco + terminal PTY, agent IA amb materialització en viu i reintents, mòbil natiu (Android/iOS), Blender, Unreal, extensions/skills/MCP, especialistes. | [Release v0.5.0](https://github.com/jpuigbert/noorbit/releases/tag/v0.5.0) |

L'índex automàtic complet (totes les versions i assets) és l'asset `versions.json` de l'últim release. Les versions velles **mai s'esborren**: qui vulgui la 0.5.0 la pot descarregar del seu release.

## Nota sobre Monaco i VS Code

Part del disseny i alguns fragments deriven o estan inspirats en Visual Studio Code i utilitzen el Monaco Editor, ambdós llicenciats sota MIT per Microsoft. El fitxer `NOTICE` de l'arrel detalla l'atribució.
