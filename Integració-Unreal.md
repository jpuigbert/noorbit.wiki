# Integració Unreal

NoOrbit es connecta a **Unreal Engine** (5.x) a través del **Remote Control API** i un *bootstrap* Python.

## Setup

1. Instal·lació dels components: `scripts/install-unreal.sh` (detecta l'engine, prepara el projecte, configura Remote Control).
2. Al projecte Unreal, activa el plugin **Remote Control** i **Remote Control API**.
3. A **Project Settings → Remote Control**, habilita el servidor (per defecte 127.0.0.1:6766).
4. A NoOrbit, obre el panell **Unreal** i prem **Connect**.

## Capacitats

- **Executar Python** dins l'editor amb el `bootstrap.py`.
- **Build** de projectes (UBT, target Development/Game).
- **Launcher**: arrencar editor o paquet.
- **Live view** amb captures de la viewport.
- **Client Python** per a tasques pesades (per exemple, generació procedural).

## Fitxers clau

- `apps/desktop/src-tauri/src/unreal/` (backend Rust): `client.rs`, `builder.rs`, `launcher.rs`, `python.rs`, `remote_control.rs`.
- `apps/desktop/src/core/unreal/client.ts` (client TypeScript).
- `apps/desktop/src/components/Unreal/`: `UnrealPanel.tsx`, `UnrealBuildPanel.tsx`, `UnrealConnectButton.tsx`, `UnrealLiveView.tsx`.
- `unreal-scripts/bootstrap.py`.
