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

## Interfície multi-pantalla (des de 0.71.11)

- **Panells redimensionables**: la barra lateral, el panell dret i el terminal tenen nanses d'arrossegament (estil VS Code); la mida es recorda entre sessions i el doble clic restableix el valor per defecte.
- **Finestres separades**: el xat de l'Agent i el terminal es poden obrir en una **finestra pròpia** a qualsevol pantalla (monitor extern…). La geometria es recorda, el tema se sincronitza en directe i en tancar-la el panell es reenganxa net al programa.

## Treball autopilotat (des de 0.71.11)

- **Jam autònoma multi-dia**: construeix jocs en fins a **7 dies** amb barra de progrés, ETA i hora de fin estimada en viu; supervisor de memòria i represa.
- **Temps personalitzable**: presets o valor exacte (minuts/hores/dies) a la Jam, WordPress i qualsevol projecte.
- **Millora de WordPress i de QUALSEVOL projecte**: la IA busca millores i bugs i els implementa sola durant el temps triat, amb recerca web headless — l'usuari no toca el PC. Veure [[Treball-autopilotat]].

## IA

- **IA nativa integrada** (des de 0.71.10): NoOrbit respon **només instal·lant-lo** — matemàtiques, coneixement i conversa sense baixar models ni GPU; és el fallback garantit quan no hi ha Ollama ni proveïdors en línia.
- Xat multi-sessió amb streaming en viu i **materialització automàtica** de fitxers.
- **Proveïdor** configurable: Ollama, LM Studio, OpenAI-compatible, Anthropic, Venice… Les claus i URLs s'han **normalitzat** i els errors d'API (401/404/429) s'expliquen en català.
- **Especialistes** amb rol, model i temperatura propis.
- **Skills** i **MCP** (Model Context Protocol).
- **Reintents automàtics** si l'equip es queda sense memòria/context (veure [[IA-en-NoOrbit]]).
- **Catàleg d'IAs** (des de 0.6.0): mida aproximada de cada model, censura, visió, generació d'imatges/vídeo.
- **Imatges al xat** (des de 0.6.0): es mostren, es copien al porta-retalls i s'enganxen (⌘V) com a entrada dels models amb visió; generació amb ComfyUI local o API.
- **Orquestrador d'IAs externes legit** (des de 0.6.0): descobreix IAs locals i fa fallback en línia només amb tokens de l'usuari, etiquetant l'origen de cada resposta.

## Navegador intern (des de 0.6.0)

- Totes les IAs del xat poden obrir i llegir pàgines i **preguntar a IAs web** (DeepSeek, ChatGPT, Claude, Gemini, Perplexity, Grok) amb directrius `NB|…` — sense cap botó.
- **Permís de l'usuari** abans de preguntar a una IA web; finestra sempre visible; el login el fa sempre la persona.
- **El codi que retorna un xat web s'aprofita**: s'extreu en blocs estructurats i la IA local l'adapta i l'escriu al projecte (`@file:`). Veure [[IA-en-NoOrbit]].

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

## Ajuda integrada

- Manual en català des de **Help → Manuals**.
