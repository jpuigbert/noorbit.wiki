# NoOrbit

**NoOrbit** és una IDE escriptora nativa per a escriptori (macOS, Windows, Linux) construïda amb [Tauri 2](https://tauri.app) + [React](https://react.dev) + [Monaco](https://microsoft.github.io/monaco-editor/). Està pensada per a desenvolupadors que volen un entorn lleuger, amb assistència d'IA local o remota i integracions reals amb eines de creació (Blender, Unreal Engine), emuladors mòbils natius i un sistema d'extensions i skills.

Aquesta wiki documenta:

- [[Instalació]] — com baixar, compilar i executar NoOrbit.
- [[Funcionalitats]] — què pots fer amb l'aplicació.
- [[IA-en-NoOrbit]] — com funciona el xat amb IA, la materialització en viu i els reintents automàtics.
- [[Desenvolupament-mòbil-natiu]] — Android (Kotlin/Compose) i iOS (Swift/SwiftUI) amb emuladors.
- [[Integració-Blender]] — connexió en viu amb Blender i execució de scripts Python.
- [[Integració-Unreal]] — Remote Control, build, launcher i scripts Python.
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
| **0.6.0** (actual) | Navegador intern per a totes les IAs (directrius `NB\|…`, amb permís de l'usuari), extracció i integració del codi dels xats web, imatges al xat, catàleg d'IAs, generació d'imatges (ComfyUI/API), orquestrador legit d'IAs externes, proveïdors robustos (Venice `venice-uncensored`, normalització de claus, errors explicats). | [Release v0.6.0](https://github.com/jpuigbert/noorbit/releases/tag/v0.6.0) |
| 0.5.0 | Editor Monaco + terminal PTY, agent IA amb materialització en viu i reintents, mòbil natiu (Android/iOS), Blender, Unreal, extensions/skills/MCP, especialistes. | [Release v0.5.0](https://github.com/jpuigbert/noorbit/releases/tag/v0.5.0) |

L'índex automàtic complet (totes les versions i assets) és l'asset `versions.json` de l'últim release. Les versions velles **mai s'esborren**: qui vulgui la 0.5.0 la pot descarregar del seu release.

## Nota sobre Monaco i VS Code

Part del disseny i alguns fragments deriven o estan inspirats en Visual Studio Code i utilitzen el Monaco Editor, ambdós llicenciats sota MIT per Microsoft. El fitxer `NOTICE` de l'arrel detalla l'atribució.
