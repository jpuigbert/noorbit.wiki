# Extensions

NoOrbit té tres mecanismes complementaris d'extensibilitat:

## Skills

Una *skill* és una carpeta amb un `SKILL.md` (instruccions en Markdown que la IA pot llegir i seguir) i recursos opcionals (scripts, plantilles). Hi ha **skills builtin** dins `apps/desktop/src-tauri/skills-builtin/`:

- `brainstorming` — pluja d'idees estructurada.
- `writing-plans` / `executing-plans` — plans d'acció.
- `test-driven-development` — cicles TDD.
- `systematic-debugging` — debugging metòdic.
- `requesting-code-review` — demanar revisió a la IA.
- `skill-creator` — crear skill noves.
- `mcp-builder` — construir servidors MCP.
- `webapp-testing` — proves E2E amb Playwright.
- `pdf` / `docx` / `pptx` / `xlsx` — operacions amb documents ofimàtics.

Des del panell **Skills** pots instal·lar, activar/desactivar i crear skill propis.

## Plugins

Els plugins afegeixen **comandos Rust** nous o **substitueixen** la UI de panells existents. La càrrega es fa en temps d'execució des de la carpeta `plugins/` de l'usuari. El codi font del sistema de plugins és a `apps/desktop/src-tauri/src/plugins/mod.rs` i `apps/desktop/src/components/Plugins/PluginManager.tsx`.

## MCP (Model Context Protocol)

MCP permet connectar **servidors externs** que exposen eines a la IA (bases de dades, APIs, fitxers remot, etc.). NoOrbit actua com a *client MCP*: els tools dels servidors es fan visibles automàticament al xat amb IA.

Configuració: **Settings → MCP Servers**. Cada servidor especifica:

- Nom.
- Comanda d'arrencada (executable + args).
- Variables d'entorn opcionals.

Els servidors MCP es poden combinar amb skills: una skill pot descriure quan usar cada tool MCP.
