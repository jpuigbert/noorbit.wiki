# Integració Unreal

NoOrbit es connecta a **Unreal Engine** (5.x) a través del **Remote Control API** i un *bootstrap* Python.

## Setup (des de la 0.71.4, quasi tot automàtic)

1. Selecciona el fitxer `.uproject` al panell **Unreal** (o deixa que NoOrbit el trobi sol a la carpeta del projecte obert) i prem **Connecta**.
2. NoOrbit **activa sol** els plugins `PythonScriptPlugin` + `RemoteControl` al `.uproject` (amb còpia de seguretat `.uproject.bak`), arrenca l'editor amb `-ExecutePythonScript` (bootstrap que obre el servidor de Remote Control al port 30010) i espera la connexió.
3. Un **watchdog cada 5 s** detecta quan l'editor ja està en marxa (o quan el tanques) sense clicar res.

Manual (només si alguna cosa falla): al projecte Unreal, activa els plugins **Remote Control** i **Python Editor Script Plugin**, i a **Window → Virtual Production → Remote Control** prem «Enable Remote Control» (servidor HTTP al port 30010).

## Capacitats

- **Executar Python** dins l'editor amb el `bootstrap.py`.
- **Build** de projectes (UBT, target Development/Game).
- **Launcher**: arrencar editor o paquet.
- **Live view** amb captures de la viewport.
- **Client Python** per a tasques pesades (per exemple, generació procedural).
- **Agent MCP** (orquestrador *One-Click*): activa els plugins `ModelContextProtocol` i
  `AllToolsets` al `.uproject`, arrenca el servidor MCP de l'editor (port 8000) i deixa que
  la IA faci **cercada de capacitats** (fins a 5 eines) i les cridi amb un màxim de 8
  rondes.
- **Importació d'actius**: `@import: model.glb` importa el fitxer a `/Game/Imports` i
  **verifica** que l'actiu s'ha creat de veritat (veure [[Integració-Godot-i-Bevy]]).

## Detecció del motor (des de 0.71.13)

- La cerca arriba a **tot el sistema**: `/Applications`, `/Users/Shared`, la carpeta de
  l'usuari i **totes les unitats montades** (discs externs, NAS, xarxa) — a macOS
  `/Volumes/*`, a Windows totes les lletres d'unitat, a Linux `/mnt`, `/media` i
  `/run/media`.
- Es reconeix el motor **sigui quin sigui el nom de la carpeta** (per exemple
  «epic games toshi» o «Jocs») i s'accepten els layouts d'Epic Games, de Windows
  (`Jocs\Epic Games`) i de Steam (`steamapps/common/Unreal Engine`).
- **Filtratge real**: només compta com a motor si té `Engine/Binaries` o `Engine/Build`;
  s'exclouen els bundles `.app` del launcher d'Epic i les carpetes buides.
- Si el motor viu en un lloc que la màquina no veu, es pot **triar la carpeta a mà**
  (panell d'Unreal → «Motor d'Unreal» → triar carpeta); la carpeta triada té prioritat
  sobre la detecció automàtica.
- Si l'Epic Games Launcher encara està baixant el motor, es mostra com a **instal·lació
  a mitges** amb la seva ruta en comptes de dir que no s'ha trobat res.

## Fitxers clau

- `apps/desktop/src-tauri/src/unreal/` (backend Rust): `client.rs`, `builder.rs`, `launcher.rs`, `python.rs`, `remote_control.rs`, `mcp.rs`, `agent.rs`.
- `apps/desktop/src/core/unreal/client.ts` (client TypeScript).
- `apps/desktop/src/components/Unreal/`: `UnrealPanel.tsx`, `UnrealBuildPanel.tsx`, `UnrealConnectButton.tsx`, `UnrealLiveView.tsx`.
- `unreal-scripts/bootstrap.py`.
