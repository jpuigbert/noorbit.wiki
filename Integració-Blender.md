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

## Solució de problemes

- **Connection refused**: verifica que l'add-on està actiu i el socket a la ruta esperada.
- **Timeout**: scripts llargs poden sobrepassar el timeout; afegeix impressió de progrés dins el script perquè el *streaming* mantingui la connexió viva.
