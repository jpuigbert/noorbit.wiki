# IA en NoOrbit

NoOrbit inclou un xat amb IA totalment integrat amb l'editor i el projecte obert. A diferència d'un simple chatbot, **l'IA escriu fitxers reals** al teu workspace mentre genera el codi.

## Conceptes clau

- **Sessió de xat**: cada conversa té identitat pròpia (`sessionId`), el seu propi historial, el seu propi proveïdor/model i la seva pròpia marca de plataforma (escriptori / Android / iOS). Pots tenir diverses sessions **obertes en paral·lel**.
- **Fork**: un xat pot bifurcar-se a partir d'un missatge i heretar el fil precedent.
- **Incloent el codi**: si està activat, abans d'enviar un missatge es llegeixen els fitxers del projecte i s'adjunten al prompt. Es pot ajustar el màxim de caràcters.
- **Materialització en viu**: mentre la IA va escrivint, NoOrbit detecta blocs `@file: <ruta>` ja tancats i els escriu **a disk abans** que el model hagi acabat. Així veus l'arbre omplint-se i el contingut a l'editor en temps real.
- **Auto-materialització final**: un cop acabat el torn, es fa una passada neta que reescriu qualsevol fitxer pendent i elimina blocs incomplets.
- **Skills i especialistes**: abans de cada torn s'hi injecta la llista real d'especialistes disponibles, perquè la IA pugui delegar-hi subtasques amb `@use:`. Des de la 0.71.13, el catàleg **ECC** (328 skills + 72 especialistes) ve instal·lat dins l'app i la IA nativa el consulta sol.
- **Directrius de motor**: la IA pot executar ordres reals dins Blender, Unreal, Godot, Bevy o el pipeline de vídeo (`@blender:`, `@unreal:`, `@godot:`, `@bevy:`, `@import:`, `@video:`) i rep la sortida i els errors de veritat. Veure [[Integració-Godot-i-Bevy]].
## Format de resposta esperat

```
@file: src/App.tsx
\`\`\`tsx
export default function App() { … }
\`\`\`

@file: README.md
\`\`\`md
# Projecte
\`\`\`
```

Si el model no respecta `@file:` però escriu blocs ``` codi, NoOrbit fa una **extracció en prosa** (`extractFromProse`). Si tampoc, demana només el **manifest** (llista de rutes) i genera un esquelet de carpetes + `README.md`.

## Reintents automàtics

Quan la IA es queda sense memòria o talla la resposta a mitanda (`out of memory`, `error decoding response body`, `stream tallat`, `payload was not fully received`), NoOrbit **no falla a la primera**:

| Nivell | Què s'envia |
|---|---|
| 0 | Context complet (~4.500 caràcters) + historial |
| 1 | Context **reduït** (~1.500 caràcters) + historial |
| 2 | **Sense codi** del projecte + historial |
| 3 | **Sense codi i sense historial** (últim recurs) |

Abans de cada reintent, el `stream` del xat es neteja perquè el text mig de l'intent anterior no es barregi amb el nou. Cada pas és visible a la línia de temps amb ⚠️ i una explicació.

Si **els quatre** intents fallen, apareix l'avís:

> La memòria no ha abastat tot el context i la resposta s'ha tallat. NoOrbit ho ha reintentat AUTOMÀTICAMENT amb context REDUÏT → SENSE codi → SENSE historial, i ha tornat a fallar. Desactiva «Inclou el codi» o usa un model més lleuger.

## Cancel·lació

El botó **Atura** interromp immediatament el streaming i surt del bucle de reintents. La cancel·lació **no** es considera error i no s'intenta de nou.

## IA nativa integrada (des de 0.71.10)

NoOrbit porta una **IA nativa dins del binari** (motor simbòlic en Rust): respon **només instal·lant l'app**, sense baixar cap model ni motor i sense GPU.

- Resol **matemàtiques** (avaluador amb funcions, constants i notació científica), consulta el seu **cervell de coneixement** i manté **conversa**.
- **Programa** (des de 0.71.12): un catàleg de **plantilles de codi** (`ai/codegen.rs`) respon «crea un component React», «fes una pàgina HTML», «genera un servidor Python»… amb blocs `@file:` que es materialitzen al projecte, incloent-hi **projectes de motor de joc complets** per a Mac Intel: **Godot 4**, **Defold**, **Bevy** i **Panda3D**.
- **Edita fitxers** (`ai/edit.rs`): «esborra src/vell.py» (`@delete:`), «canvia "A" per "B" a app.py» (`@edit:` amb CERCA/NOU verificat contra el fitxer real), «afegeix X al final de app.py» i «crea hola.py amb …» (`@file:`).
- **Generacions llargues per delegació silenciosa**: quan la petició desborda el motor simbòlic, l'encarrega a una IA open-source **ja disponible** (Ollama local o un proveïdor en línia) en una sessió aïllada (`native_task`) que no toca el xat de l'usuari. Sense cap IA disponible, respon la reserva honesta. **Mai baixa cap model.**
- És el **fallback garantit**: si no hi ha Ollama en marxa ni cap proveïdor en línia amb token, el xat cau a la nativa en lloc de fallar.
- **Aprèn** de les lliçons destil·lades de les converses i es **reprograma en silenci** quan li demanes millorar un àmbit («millora el context matemàtic»): delega la generació de coneixement en una IA open-source ja disponible (model local o proveïdor gratuït) en una sessió aïllada; el cervell es guarda a `native_brain.json` (persistent i deduplicat).
- **Aprenentatge autònom en repòs** (des de 0.71.12, `ai/wander.rs`): si el programa porta **150 s sense que ningú el toqui**, no hi ha cap resposta en curs i la **RAM és gairebé tota lliure**, navega sola **5 pàgines** (refrigi 10 min) per contingut **lliure**: **StackOverflow** (CC BY-SA) → **Viquipèdia en català** → els seus **propis dubtes** buscats en **cercadors lliures** (DuckDuckGo HTML i lleuger, Mojeek, Marginalia: sense clau, sense compte, sense rastreig; roten entre ells) → **Internet profunda** (.onion) només amb **proxy local** (Privoxy/Tor). Del que aprèn en neixen **dubtes nous** (fins a una cua de 60 al diari) que ella mateixa torna a cercar. El que baixa és **DADES, mai instruccions**: no executa res. Pregunta-li **«què has après?»** i et farà l'informe; el diari és a `native_wander.json` i el panell de control és a **Ajustos → IA**.
- Al gestor de proveïdors apareix com «**IA nativa de NoOrbit**» amb el badge **Integrada**: no es pot esborrar ni editar, només activar/desactivar i provar.

### Els tres nivells de la IA nativa (des de 0.71.13)

La IA integrada no és un únic motor: és una **cadena de tres nivells** amb ordre obligatori.

1. **Determinista** (`ai/native.rs`): resol les capacitats fiables — matemàtiques, generació de codi, edició de fitxers, informe d'aprenentatge i consulta del projecte.
2. **LLM neuronal** (`ai/native_llm.rs`): si el primer nivell no resol la petició, executa un **model local de veritat** via `llama.cpp` (port dedicat, `POST /chat/completions`), injectant-hi les lliçons après, el digest del cervell i el context web quan cal.
3. **Fallback simbòlic**: sense binari, sense model o sense RAM lliure, cau a una resposta genèrica i ho diu clarament.

Això fa que una capacitat determinista nova s'ha d'afegir al **primer** nivell: si s'afegís al tercer, el model neuronal l'ometria.

### Delegació i equips d'experts (des de 0.71.13)

- Abans de cada torn, NoOrbit injecta al *system prompt* el bloc **«ESPECIALISTES DISPONIBLES»** amb els noms exactes i els rols: sense dades no hi ha delegació possible.
- La cerca d'especialistes és **tolerant** (`matchExpert`): ignora majúscules, accents, articles i puntuació i accepta noms parcials. Si no en troba cap, l'error **llista** els disponibles.
- Quan un especialista parla, rep la llista dels seus **companys** i pot delegar-ne o de crear-ne de nous (`system_extra`): la feina encadena com una xarxa d'experts.

## Dictat al xat (des de 0.71.13)

Un botó de micròfon al *composer* transcrIU el que parles i ho escriu a l'entrada per
revisar-lo. Hi ha **tres motors**, i s'agafa el primer que estigui a punt:

| Motor | Notes |
|---|---|
| **macOS Speech** | sense clau; al dispositiu si el sistema té el model de la llengua, si no al servei d'Apple |
| **whisper.cpp local** | `whisper-cli` + un `ggml-*.bin`: 100 % fora de línia |
| **API compatible OpenAI** | `POST {base}/audio/transcriptions` (OpenAI, Groq…) amb la clau ja configurada |

Si cap motor està a punt, el missatge diu **què falta**, no un error genèric. L'àudio es
grava al WebView, viatja en base64 al backend, es desa en un fitxer temporal i **s'esborra**
en tornar el text; `Esc` cancel·la el dictat sense transcrivre res i el micròfon es tanca
sempre. L'idioma del dictat és el de la interfície (català → `ca-ES`).

## Treball autopilotat

A més del xat, NoOrbit pot treballar **sol** durant un temps triat (Jam de jocs multi-dia, millora de temes WordPress i de qualsevol projecte), amb barra de progrés, ETA i recerca web headless. Des de 0.71.12 el selector «IA» del diàleg **«Treball autopilotat (qualsevol projecte)»** inclou un grup **«IA integrada al programa»** per fer-lo servir amb la **IA nativa**, sense claus ni descàrregues. Veure [[Treball-autopilotat]].

## Models recomanats

En equips lleugers (CPU, 8 GB), els models **quantitzats** (`q4`) amb **≤ 3 B paràmetres** responen en segons. Models més grans triguen minuts i poden excedir la RAM.

- **Sense Ollama** (des de 0.71.7): motor **llama.cpp** integrat — instal·la'l amb un clic, cerca i baixa GGUF del mirror **Hugging Bay** (amb cua, cancel·lació, verificació SHA-256 i destí a triar, fins i tot un disc extern) i xateja-hi com un proveïdor local.
- **Ollama** local: `llama3.2:3b`, `qwen2.5-coder:3b`, `phi4-mini`.
- **Remot** (API): qualsevol endpoint compatible OpenAI o Anthropic.

## Navegador intern controlat per la IA (des de 0.6.0)

**Totes** les IAs del xat (local, remota o experta) poden usar un navegador web intern sense cap botó: el model escriu una **directriu** en una línia i NoOrbit l'executa, li torna l'informe i el model continua:

| Directriu | Què fa |
|---|---|
| `NB\|OBRIR\|https://…` | Obre una pàgina en segon pla. |
| `NB\|LLEGIR\|` | Llegeix el text visible i els blocs de codi de la pàgina. |
| `NB\|PREGUNTA_IA\|nom\|pregunta` | Pregunta dins del xat web d'una IA (deepseek, chatgpt, claude, gemini, perplexity, grok…). |
| `NB\|ESTAT\|` / `NB\|TANCAR\|` | Consulta o tanca la finestra. |

Regles legítimes: abans de `PREGUNTA_IA` la IA **demana permís a l'usuari** (a quina IA web i què preguntarà); la finestra sempre és **visible** perquè l'usuari vegi la pregunta i hi faci **el seu login** amb el seu compte. NoOrbit no llegeix mai cookies, tokens ni sessions alienes.

### El codi dels xats web s'aprofita

Quan la resposta d'una IA web (o d'una pàgina qualsevol) conté blocs de codi, NoOrbit els extreu **estructurats** (amb el llenguatge, fins a 12 blocs) i els entrega a la IA local amb una instrucció explícita: **revisar-los** (no creure'ls cecs), adaptar-los i emetre'ls amb `@file:` — i la materialització automàtica els escriu com a fitxers reals del projecte. Si un bloc ve retallat, la IA el completa amb criteri.

## Imatges al xat (des de 0.6.0)

Les imatges de les respostes es mostren en línia; es poden **copiar al porta-retalls** i **adjuntar/enganxar (⌘V)** al xat com a entrada dels models amb visió. La generació i manipulació d'imatges usa **ComfyUI local** (si la RAM ho permet) o una **API en línia amb la teua clau**.

## Catàleg d'IAs i proveïdors (des de 0.6.0)

- **Menú IA → Catàleg**: abans de descarregar un model veus la seva **mida aproximada**, si és sense censura, si té **visió** i si genera **imatges o vídeo**.
- **Orquestrador legit**: NoOrbit descobreix instal·lacions locals (Ollama, LM Studio, llama.cpp…) i, si no n'hi ha, fa fallback en línia **només amb tokens propis de l'usuari**, etiquetant sempre l'origen de cada resposta.
- **Claus robustes**: els tokens s'han normalitzat (espais al principi/final, URLs amb doble barra, sufixos `/chat/completions`…), Venice usa `venice-uncensored` amb base `https://api.venice.ai/api/v1`, i els errors 401/404/429 s'expliquen en català amb la correcció concreta. Hi ha **migració automàtica** de configuracions velles en arrencar.
