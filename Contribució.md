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
   cargo check --all-targets       # a apps/desktop/src-tauri/
   cargo test --lib                # a apps/desktop/src-tauri/
   cargo test --workspace          # a crates/
   pnpm typecheck                  # a apps/desktop/
   pnpm lint
   pnpm test
   ```
5. Obre un PR explicant **què** canvies i **per què**. Adjoca captures si afecten la UI.

## Portes de qualitat (CI)

`.github/workflows/ci.yml` s'executa a **cada push a `main`** i a **cada pull request**,
amb tres jobs:

| Job | Què comprova |
|---|---|
| `frontend` | `pnpm typecheck`, `pnpm lint` (ESLint react-hooks), `pnpm test` (Vitest) i un **detector de selectors zustand inestables** (el patró `use…Store((s) => … .filter(/.map(/Object.values)` que ja ha causat dues vegades la finestra en blanc, React #185). |
| `backend` | `pnpm build` (el `frontendDist` ha d'existir per al proc-macro `generate_context!`) + `cargo check --all-targets` + `cargo test --lib` amb les mateixes dependències de WebKit que el release. |
| `crates` | `cargo check --workspace --all-targets` + `cargo test --workspace` (els crates de la Jam: són 100+ tests purs i no depenen de Tauri). |

## Publicar una versió (release multiplaform)

`.github/workflows/release.yml` construeix i publica els instal·ladors dels **tres
sistemes operatius**:

1. **Actualitza la versió** a `apps/desktop/src-tauri/tauri.conf.json`,
   `apps/desktop/package.json` i `apps/desktop/src-tauri/Cargo.toml` (mateix valor a
   tots tres).
2. **Escriu les novetats** a l'entrada nova del `CHANGELOG.md` (el cos del commit del tag
   es converteix en les notes del release).
3. **Commit i etiqueta**:
   ```bash
   git add -A
   git commit -m "v0.71.13-alpha: <resum de les novetats>"
   git tag v0.71.13-alpha
   git push origin main
   git push origin v0.71.13-alpha   # els tags lightweight NO s'empenyen amb --follow-tags
   ```
4. La **CI** fa el resto: un job de portes de qualitat i després la matriu de build
   (`macos-universal`, `windows`, `linux`), la **firma ad-hoc** de la `.app` a macOS
   (amb regeneració del DMG), la publicació del release i la regeneració de
   `versions.json`.

Els releases vells **no s'esborren mai**: cada tag és un release independent i la versió
nova passa a ser la «Latest» (`make_latest`).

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
