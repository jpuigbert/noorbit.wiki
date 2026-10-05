# Desenvolupament mòbil natiu

NoOrbit pot generar codi **100 % natiu** per a **Android** i **iOS**, sense embolcalls web ni frameworks creuats. Cada xat té un selector de plataforma que canvia el *system prompt* perquè el model escrigui només tech nativa.

## Selector de plataforma

A la part superior del panell **Agent** hi ha tres botons: **Escriptor · Android · iOS**. El que triïs s'emmagatzema a la sessió (`platform: "desktop" | "android" | "ios"`) i:

- S'afegeix un *preamble* al system prompt (`PLATFORM_ANDROID` o `PLATFORM_IOS`) que obliga el model a usar l'estructura i llibreries oficials.
- En mode **scaffold** (crear projecte), la IA genera tots els fitxers dins l'estructura canònica.

## Android (Kotlin + Jetpack Compose)

**Requisits**:

- Android SDK instal·lat (reconegut automàticament via `ANDROID_HOME`, `ANDROID_SDK_ROOT`, `~/Library/Android/sdk`, `~/Android/Sdk`, `%LOCALAPPDATA%\Android\Sdk`).
- Almenys un **AVD** creat amb `avdmanager` o Android Studio.

**Estructura generada**:

```
app/
  src/main/
    java/<pkg>/MainActivity.kt
    java/<pkg>/ui/…             ← composable screens
    java/<pkg>/data/…           ← repositories
    res/values/strings.xml
    AndroidManifest.xml
  build.gradle.kts
build.gradle.kts
settings.gradle.kts
gradle.properties
```

**Regles del model** (via `PLATFORM_ANDROID`):

- Kotlin ≥ 1.9, Compose ≥ 1.6, Material 3.
- `minSdk = 24`, `targetSdk = 34`.
- No XML layouts, tot **composable**.
- No Java, no XML de recursos de layout.

**Emulador**:

Des del panell **Mobile → Android**:

- **Start** arrenca l'AVD seleccionat (es fa `setsid` per deslligar-lo del pare i que sobrevisqui).
- **Live view** fa captures periòdiques via `adb exec-out screencap -p` i les mostra a la UI (base64 PNG).
- **Stop** executa `adb emu kill`.

## iOS (Swift + SwiftUI)

**Requisits**: només a **macOS**, amb Xcode i almenys un simulador creat (`xcrun simctl list devices`).

**Estructura generada**:

```
Sources/AppName/
  AppNameApp.swift              ← @main App
  ContentView.swift             ← root
  Views/…                       ← SwiftUI screens
  Models/…                      ← structs + ObservableObject
Resources/
  Assets.xcassets
Package.swift                   o AppName.xcodeproj
```

**Regles del model** (via `PLATFORM_IOS`):

- Swift ≥ 5.10, iOS ≥ 17.
- Tot **SwiftUI**, no UIKit.
- Sense Storyboards ni XIB.
- Persistència amb `@AppStorage`, `SwiftData` o `FileManager` — no Core Data manual.

**Simulador**:

Des del panell **Mobile → iOS**:

- **Boot** executa `xcrun simctl boot <udid>`.
- **Open** obre `Simulator.app` amb `--args -CurrentDeviceUDID <udid>`.
- **Live view** usa `xcrun simctl io <udid> screenshot <file>` periòdicament i mostra la imatge a la UI.
- **Shutdown** executa `xcrun simctl shutdown <udid>`.

> Nota: iOS **no** permet incrustar la finestra del simulador dins una altra app. La "vista en directe" es basa en captures d'screen cada 2,5 s.

## Flux recomanat

1. Crea un xat nou → selecciona **Android** o **iOS**.
2. Prem **Crea al projecte** (scaffold) i descriu l'app.
3. La IA genera tots els fitxers mentre els veus aparèixer a l'arbre (materialització en viu).
4. Obre el panell **Mobile** i arrenca l'emulador.
5. Itera: demana canvis al mateix xat, la IA reescriu els fitxers afectats.

## Límits coneguts

- NoOrbit **no** compila ni install APK/.app automàticament. Fes servir Gradle / Xcode des del terminal integrat.
- La llista d'AVDs i simuladors es refresca manualment amb **Re-scan**.
