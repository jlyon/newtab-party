# newtab.party for Google TV

An Android TV / Google TV app that plays the daily game at https://newtab.party, built for a TV remote, including Bluetooth remotes.

It is a full-screen WebView plus a remote-control layer in `app/src/main/java/party/newtab/tv/MainActivity.java`. No AndroidX or Kotlin, so the only build inputs are a JDK, the Android SDK and Gradle.

## Remote controls

| Button | Remote mode (action games) | Pointer mode (card, board and tap games) |
|---|---|---|
| Arrows | Arrow keys in the game | Move the on-screen cursor (hold to speed up) |
| OK | Enter + Space (start, then the action button; hold to charge) | Tap; hold to drag or long-press |
| Back | Close an open panel, go back, press twice to exit | Same |
| Hold Back | Switch modes | Switch modes |
| Menu, Play/Pause, Info | Switch modes | Switch modes |

The app picks the mode from the game's `controls` text in `games.json`: games that mention arrows, WASD or the D-pad get remote mode, and so do one-button Space games (unless they also need drag, draw, place, pick or aim on screen). Everything else gets the pointer. The app also hides the Add to Chrome buttons.

TV GPUs are weak, so the app reports a pixel ratio of 1 to game pages (it rewrites `/games/*.html` on the way in). Games then draw a quarter of the pixels on a 1080p TV, which stopped the freezes on a 2 GB TCL set. If the TV's memory manager kills the page renderer, the app reloads the home page instead of closing. A manual switch is remembered for that game.

Bluetooth remotes work if they send standard keys: arrows, OK or Enter, and Back or Escape. Gamepads work too (A is OK, B is Back, Y switches modes). Air-mouse remotes drive the page directly, and the virtual cursor hides while they move.

Pair a remote on the TV under Settings, then Remotes & Accessories, then Pair remote or accessory.

## Build

Needs JDK 17 or newer and the Android SDK with platform 36, build-tools and platform-tools. The Gradle wrapper is checked in, so Gradle itself downloads on the first run.

```bash
cd tv
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties   # first time only
./gradlew assembleDebug    # writes app/build/outputs/apk/debug/app-debug.apk
```

## Install on a Google TV

1. On the TV, open Settings, then System, then About, and click Android TV OS build seven times to unlock developer options.
2. In Settings, then System, then Developer options, turn on USB debugging.
3. Newer Google TVs (Android 14 and up) refuse `adb connect <ip>:5555`. On those, also turn on Wireless debugging in Developer options, open it, and choose Pair device with pairing code. The screen shows a pairing address and code, and above it a separate IP address and port for connecting.

```bash
adb pair <pairing-ip:port>        # enter the 6-digit code when asked
adb connect <connect-ip:port>     # older TVs: adb connect <tv-ip>:5555
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

`adb` lives in `~/Library/Android/sdk/platform-tools/` if it isn't on your PATH. On macOS, if `adb` says "No route to host", allow Local Network access for your terminal in System Settings, then Privacy & Security, then Local Network.

The app shows up in the TV's Apps row as newtab.party (or under Settings, then Apps, then See all apps).
