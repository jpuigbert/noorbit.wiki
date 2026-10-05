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

## Models recomanats

En equips lleugers (CPU, 8 GB), els models **quantitzats** (`q4`) amb **≤ 3 B paràmetres** responen en segons. Models més grans triguen minuts i poden excedir la RAM.

- **Ollama** local: `llama3.2:3b`, `qwen2.5-coder:3b`, `phi4-mini`.
- **Remot** (API): qualsevol endpoint compatible OpenAI o Anthropic.
