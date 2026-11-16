# IA en NoOrbit

NoOrbit inclou un xat amb IA totalment integrat amb l'editor i el projecte obert. A diferència d'un simple chatbot, **l'IA escriu fitxers reals** al teu workspace mentre genera el codi.

## Conceptes clau

- **Sessió de xat**: cada conversa té identitat pròpia (`sessionId`), el seu propi historial, el seu propi proveïdor/model i la seva pròpia marca de plataforma (escriptori / Android / iOS). Pots tenir diverses sessions **obertes en paral·lel**.
- **Fork**: un xat pot bifurcar-se a partir d'un missatge i heretar el fil precedent.
- **Incloent el codi**: si està activat, abans d'enviar un missatge es llegeixen els fitxers del projecte i s'adjunten al prompt. Es pot ajustar el màxim de caràcters.
- **Materialització en viu**: mentre la IA va escrivint, NoOrbit detecta blocs `@file: <ruta>` ja tancats i els escriu **a disk abans** que el model hagi acabat. Així veus l'arbre omplint-se i el contingut a l'editor en temps real.
- **Auto-materialització final**: un cop acabat el torn, es fa una passada neta que reescriu qualsevol fitxer pendent i elimina blocs incomplets.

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
- És el **fallback garantit**: si no hi ha Ollama en marxa ni cap proveïdor en línia amb token, el xat cau a la nativa en lloc de fallar.
- **Aprèn** de les lliçons destil·lades de les converses i es **reprograma en silenci** quan li demanes millorar un àmbit («millora el context matemàtic»): delega la generació de coneixement en una IA open-source ja disponible (model local o proveïdor gratuït) en una sessió aïllada; el cervell es guarda a `native_brain.json` (persistent i deduplicat).
- Al gestor de proveïdors apareix com «**IA nativa de NoOrbit**» amb el badge **Integrada**: no es pot esborrar ni editar, només activar/desactivar i provar.

## Treball autopilotat

A més del xat, NoOrbit pot treballar **sol** durant un temps triat (Jam de jocs multi-dia, millora de temes WordPress i de qualsevol projecte), amb barra de progrés, ETA i recerca web headless. Veure [[Treball-autopilotat]].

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
