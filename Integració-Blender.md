# Integració Blender

NoOrbit es connecta a **Blender** obert per executar scripts Python en directe i inspeccionar l'escena.

## Com funciona

1. A l'arrel del repo hi ha `blender-scripts/noorbit_bridge.py`.
2. A Blender: **Edit → Preferences → Add-ons → Install** i selecciona'l, o copia'l a la carpeta d'add-ons.
3. Activa l'add-on; obre un socket local (per defecte, 127.0.0.1).
4. A NoOrbit, obre el panell **Blender** (barra lateral dreta) i prem **Connect**.

## Què pots fer

- Executar qualsevol expressió o script Python dins la sessió de Blender (via el socket).
- Llegir l'escena (objectes, materials, càmeres) i mostrar-la a la UI.
- Capturen de la viewport com a imatge per revisar resultats.
- La IA pot generar scripts Blender a partir d'una descripció en llenguatge natural.
- **Executar Blender en headless** (`@blender-headless:`) quan no hi ha cap Blender obert: la IA modela, texturitza i **exporta** sense dependent de la finestra.

## Exportar i importar al motor: el pont d'actius

Si la IA crea alguna cosa en Blender, pot deixar-la **directament dins del joc**:

1. La IA exporta l'actiu (per exemple un `.glb`) a la carpeta **`EngineWork/Exports/`**
   del projecte — que queda dins del repositori, versionable.
2. La IA emet la directriu **`@import:`**:

   ```text
   @import: model.glb             # al motor detectat (Godot, Bevy o Unreal)
   @import: godot model.glb       # forçant el destí
   @import: unreal model.glb
   ```

3. NoOrbit resol el fitxer (per nom, ruta relativa o ruta absoluta) i l'importa:
   - **Godot** → copia a `assets/`, crea l'escena `scenes/<nom>.tscn` que l'instancia i
     reimporta en headless.
   - **Bevy** → copia a `assets/` (el codi Rust el llegeix amb `asset_server.load`).
   - **Unreal** → import real via la Remote Control API, que **verifica** que l'actiu s'ha
     creat.

**Res no s'importa automàticament**: sense la directriu `@import:` no es mou cap fitxer.
El moment d'importar el decideix la IA. Veure [[Integració-Godot-i-Bevy]].

## Solució de problemes

- **Connection refused**: verifica que l'add-on està actiu i el socket a la ruta esperada.
- **Timeout**: scripts llargs poden sobrepassar el timeout; afegeix impressió de progrés dins el script perquè el *streaming* mantingui la connexió viva.
