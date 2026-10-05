# Contribució

Gràcies per interessar-te a millorar NoOrbit! Aquesta pàgina recull les convencions del projecte.

## Configura el teu entorn

Vegeu [[Instal·lació]].

## Estil de codi

- **Rust**: `cargo fmt` i `cargo clippy -- -D warnings` han de passar nets.
- **TypeScript**: `tsc --noEmit` sense errors; `eslint` si hi ha config.
- **Noms**: `snake_case` a Rust, `camelCase` a TS, **kebab-case** a fitxers i rutes dins `src-tauri/`.
- **Missatges i interfície**: **en català** per defecte (veure `apps/desktop/src/i18n/locales/ca.json`). Si afegeixes un idioma nou, crea el JSON corresponent a `locales/`.

## Estructura de commits

Usa el format **Conventional Commits**:

```
<tipo>(<àmbit>): <descripció curta en present>

<opcional: cos amb motivació i detalls>
```

Exemples:

- `feat(mobile): afegeix live view per AVD Android`
- `fix(ai): reintenta automàticament amb context reduït en OOM`
- `docs(wiki): afegeix pàgina d'arquitectura`

## Flux de treball

1. Fes un **fork** del repo.
2. Crea una branca: `git checkout -b feat/<nom-descritiu>`.
3. Fes commits petits i enfocats.
4. Abans d'obrir un PR, executa:
   ```bash
   cargo check                     # a apps/desktop/src-tauri/
   pnpm tsc --noEmit               # a apps/desktop/
   pnpm vite build                 # a apps/desktop/
   ```
5. Obre un PR explicant **què** canvies i **per què**. Adjoca captures si afecten la UI.

## Afegeix una pàgina a la wiki

La wiki és un repo git separat:

```bash
git clone https://github.com/jpuigbert/noorbit.wiki.git
cd noorbit.wiki
$EDITOR Novapagina.md
git add Novapagina.md && git commit -m "docs: afegeix Novapagina"
git push
```

Enllaça entre pàgines amb la sintaxi `[[NomPagina]]` (GitHub GFM wiki).

## Reportar errors

Obre un issue a <https://github.com/jpuigbert/noorbit/issues> amb:

- Versió de NoOrbit i SO.
- Passos per reproduir.
- Registre (devtools console + `tauri` logs).
- Captura si aplica.

## Llicència

En contribuir, aceptes que el teu codi es distribueix sota **MIT** (veure `LICENSE` i `NOTICE`).
