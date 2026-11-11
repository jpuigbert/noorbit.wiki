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

## Fitxers clau

- `apps/desktop/src-tauri/src/unreal/` (backend Rust): `client.rs`, `builder.rs`, `launcher.rs`, `python.rs`, `remote_control.rs`.
- `apps/desktop/src/core/unreal/client.ts` (client TypeScript).
- `apps/desktop/src/components/Unreal/`: `UnrealPanel.tsx`, `UnrealBuildPanel.tsx`, `UnrealConnectButton.tsx`, `UnrealLiveView.tsx`.
- `unreal-scripts/bootstrap.py`.
