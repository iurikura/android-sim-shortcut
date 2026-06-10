# SIM Settings Shortcut

A minimal Android app that opens the SIM settings screen on Pixel 9 with a single tap.

Pixel 9でSIM設定画面（Network & Internet → SIMs）を1タップで開くアプリ。ショートカットメーカー等では到達できない設定画面に直接アクセスする。

## Requirements

- macOS with Homebrew
- Pixel 9 (or similar Pixel device running Android 13+)
- USB cable

## Setup (Mac)

```bash
# Install Android command line tools
brew install --cask android-commandlinetools

# Install SDK components
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
yes | sdkmanager --licenses
sdkmanager "platforms;android-34" "build-tools;34.0.0" "platform-tools"
```

## Build

```bash
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
./gradlew assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`

## Install on Device

### Pixel side

1. Settings → About phone → tap "Build number" 7 times (enables Developer options)
2. Settings → System → Developer options → USB debugging ON
3. Connect via USB cable
4. Accept the "Allow USB debugging" dialog on the phone

### Mac side

```bash
export PATH="$PATH:/opt/homebrew/share/android-commandlinetools/platform-tools"
adb devices          # verify device is listed
adb install app/build/outputs/apk/debug/app-debug.apk
```

## Usage

Tap "SIM Settings" on your home screen. It immediately opens the SIM settings and exits itself (won't appear in Recents).

## Uninstall

```bash
adb uninstall com.shortcut.simsettings
```

## How It Works

On launch, the app tries these Intents in order and opens the first one that succeeds:

1. `MobileNetworkListActivity` — Pixel's SIM list screen
2. `ACTION_NETWORK_OPERATOR_SETTINGS`
3. `ACTION_DATA_ROAMING_SETTINGS`
4. `ACTION_WIRELESS_SETTINGS` (fallback)

## License

MIT
