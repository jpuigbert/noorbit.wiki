# Treball autopilotat (Jam, WordPress i qualsevol projecte)

NoOrbit pot treballar **sol** durant el temps que li diguis: tria una durada, prem un botó i **no toquis el PC per a res**. La IA cerca informació a internet sola (recerca *headless* per HTTP, sense finestres ni sessions), fa peticions extra i escriu fitxers reals al projecte, passada a passada, fins a completar el temps triat.

Hi ha tres portes d'entrada, totes amb el mateix motor autopilotat:

| Porta | Menú | Què fa |
|---|---|---|
| **Jam autònoma** (jocs) | IA → Jam autònom (agent en segon pla) | Planifica i construeix un joc sencer en diversos dies, amb supervisor de memòria i represa. |
| **Temes WordPress** | Zip → Empaqueta tema WordPress… | Crea un tema i, si vols, el **millora contínuament** durant un temps extra. |
| **Qualsevol projecte** | IA → Treball autopilotat | Millora un projecte existent (joc, web, backend, eina…) durant el temps triat. |

## Temps de treball: presets i temps exacte

Totes tres portes ofereixen els mateixos presets (15 min, 30 min, 1 h, 2 h, 4 h, 8 h, 1 dia…) i, a més, l'opció **«Personalitzat…»**: un valor exacte amb unitat (**minuts / hores / dies**), retallat automàticament a **1 minut … 7 dies** (el sostre també s'aplica al backend).

- La **Jam** s'atura sola quan acaba el pla o quan arriba al sostre de durada.
- La **millora de WordPress i de qualsevol projecte** *omple* el temps triat: cada passada busca millores i bugs i implementa tot el que se li acudeix (rendiment, accessibilitat, SEO, seguretat, noves funcionalitats, qualitat de codi i tests), acumulant millores fins que s'acaba el pressupost.

## Barra de progrés i ETA en viu

El component compartit `WorkProgress` mostra, en temps real:

- **Temps transcorregut** i **temps restant** (pressupost triat).
- **Barra de progrés**: a la Jam es calcula pel ritme real de tasques completades; a la millora contínua, pel temps consumit del pressupost.
- **Hora de fin estimada** (p. ex. «dl. 16/11 · 14:30»), recalculada cada segon.
- Comptador de **passades** i **fitxers canviats**, detall de l'última passada i botó **«Atura»**.

L'ETA de la Jam es retalla al sostre de durada triada: mai promet acabar més tard del límit.

## 100% autopilotat: l'usuari no toca el PC

La recerca d'informació és **headless**: només cerques web i descàrrega de pàgines per HTTP (documentació, APIs, solucions), mai navegador visible ni preguntes a IAs web que requerisquen login. No es demana sessió, captcha, permís ni confirmació en cap moment. Les escriptures van directes al projecte amb rutes sanejades (mai fora de la carpeta triada).

Tancar el diàleg **no atura la feina**: el motor continua en segon pla i, en reobrir-lo, es recupera l'estat en viu (event `project://work` / `jam://event`). El botó «Atura» és l'única manera d'interrompre'l abans d'hora.

## Millora de qualsevol projecte (des de 0.71.11)

1. Obre **IA → Treball autopilotat** (o la paleta d'ordres).
2. Assenyala la **carpeta del projecte** existent.
3. Explica l'**objectiu** (què vols que la IA hi faci).
4. Tria la **IA** (model local o proveïdor en línia) i el **temps** (preset o personalitzat).
5. Prem **«Comença»**: la IA detecta el perfil del projecte (WordPress si ho és, genèric en cas contrari) i treballa sola fins a completar el temps.

El backend (`project_work`) rota els focus de millora a cada passada (bugs → rendiment → accessibilitat/UX → SEO/documentació → seguretat → noves funcionalitats → qualitat/tests), consulta els fitxers reals del projecte i escriu els canvis directament. Els errors d'una passada no aturen el bucle: es registren i es continua.

## El motor de la Jam (des de 0.71.13)

Al panell Jam es tria **el motor** del projecte:

| Motor | Notes |
|---|---|
| **🎮 Godot 4** | el *planner* l'escriu com a «Godot 4 / GDScript» |
| **🦀 Bevy (Rust)** | el *planner* l'escriu com a «Rust + ECS» (no «bevy» a secas), perquè el model escrigui codi compatible |
| **🎬 Unreal 5** | amb build i scripts Python |
| **🧊 Blender** | per a contingut 3D |
| **Unity**, **🌐 Web / HTML** | per a jocs de navegador |

Amb Godot i Bevy, la Jam pot **verificar** el que ha fet: `@godot: import` reimporta els
actius, `@godot: run` arrenca l'escena i `@bevy: build` compila el projecte Rust — l'error
torna al model, que el pot corregir.

El botó **«Obre al motor»** obre el projecte a l'editor corresponent (Godot, Bevy via
Terminal amb `cargo run`, o Unreal).

## Quina IA treballa (des de 0.71.13)

El capçal del panell Jam mostra **el proveïdor i el model reals** que estan treballant
(p. ex. «OpenAI · gpt-4o-mini», «Ollama · llama3», «IA nativa de NoOrbit»). És el
**mateix** que rep el procés fill: si Ollama no és en marxa, hi ha la mateixa caiguda que
al xat (el primer proveïdor en línia amb clau i, si no n'hi ha cap, la IA integrada).

## «Atura» atura de debò (des de 0.71.13)

- La fase de **pla** és cancel·lable: el token es mira de debò i el botó reflecteix
  l'estat («Aturant…»).
- L'agent fill **ni tan sols arrenca** si l'aturada ja s'ha demanat.
- La fase de pla té un sostre de temps per damunt del pressupost del planner, perquè els
  seus reintents no es perdin.
- **Només hi pot haver una Jam a la vegada**: es reserva amb un compare-and-swap abans de
  qualsevol espera, de manera que dues finestres no poden colar-se alhora al mateix
  repositori.

## Veure també

- [[Funcionalitats]] — vista general de l'aplicació.
- [[IA-en-NoOrbit]] — xat, materialització en viu i reintents automàtics.
- [[Integració-Godot-i-Bevy]] — motors de primera classe i el pont d'actius.
- [[Instalació]] — binaris per a macOS, Windows i Linux.