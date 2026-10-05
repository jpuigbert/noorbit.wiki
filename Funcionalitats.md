# Funcionalitats

## Editor

- **Monaco Editor** amb resaltat de sintaxi, autocompletat i multi-cursor.
- Pestaines múltiples, arrossegament per reorganitzar, tancament ràpid amb `Cmd/Ctrl+W`.
- **Quick Open** (`Cmd/Ctrl+P`) per buscar fitxers del projecte.
- **Search Palette** (`Cmd/Ctrl+Shift+F`) per cerca en text a tot el workspace.
- **Command Palette** (`Cmd/Ctrl+Shift+P`) amb totes les accions.

## Projecte i workspace

- Obertura de carpetes natives, vista d'arbre, creació/duplicat/renomat/eliminació.
- Detecció automàtica de rutes del git recent.
- Persistència de la sessió: què estava obert, posició del cursor, xats.

## Git

- Panell amb `status`, `diff` per fitxer, `stage/unstage`, commit, `push/pull`, `branch` i log.
- Integració amb el CLI `git` del sistema.

## Terminal

- Terminal integrat (xterm.js) connectat a un PTY real via backend Rust.
- Multi-sessió i redimensionat.

## IA

- Xat multi-sessió amb streaming en viu i **materialització automàtica** de fitxers.
- **Proveïdor** configurable: Ollama, LM Studio, OpenAI-compatible, Anthropic.
- **Especiales** amb rol, model i temperatura propis.
- **Skills** i **MCP** (Model Context Protocol).
- **Reintents automàtics** si l'equip es queda sense memòria/context (veure [[IA-en-NoOrbit]]).

## Extensions

- Plugins, skills instal·lables, i connexió amb servidors MCP (veure [[Extensions]]).

## Eines de creació

- **Blender**: connexió socket en viu, execució de scripts Python, vista prèvia d'escena.
- **Unreal**: Remote Control API, build, launcher, scripts Python.
- **Playwright / navegador**: preview i proves E2E.

## Mòbil natiu

- Selector de plataforma (escriptori / Android / iOS) per xat.
- Llistat i arrencada d'AVDs i simuladors iOS.
- **Live view** de l'emulador amb captures periòdiques.
- Prompts de sistema específics per garantir codi **100 % natiu** (Kotlin+Compose, Swift+SwiftUI).

## Internacionalització

- Català com a idioma base, extensible a altres (fitxers JSON a `apps/desktop/src/i18n/locales/`).

## Ayuda integrada

- Manual en català des de **Help → Manuals**.
