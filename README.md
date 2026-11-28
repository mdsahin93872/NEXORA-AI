# NEXORA AI — Android Smart Assistant (Kotlin + Jetpack Compose)

Tagline: *Your intelligent mobile companion* · Bengali-first UI (English included).

## Features implemented
| Area | What is in the code |
|---|---|
| AI chat | Chat UI, history (new chat / restore / delete), clear with confirmation, typing state, error + retry, "Explain more" button, concise/detailed style, Bangla / English / mixed. Any **OpenAI-compatible** HTTPS endpoint. |
| Voice | Push-to-talk `SpeechRecognizer`, recognised text is **editable before sending**, TTS read-aloud, pause/resume/stop, speed, voice selection. Mic permission asked only when you tap the mic. |
| Phone assistance | Open apps (launcher intents), open Settings screens (Wi-Fi, Bluetooth, display, sound, location, battery, accessibility). Optional Accessibility service: scroll, find-on-screen, tap a visible button — **always with preview + confirm**, visible overlay with Stop button, refuses password / pay / send / delete style controls. |
| App launcher | Searchable list, favourites, recents. Uses `<queries>` (no `QUERY_ALL_PACKAGES`). |
| Web search | No key: opens browser (DuckDuckGo). With Brave Search API key: shows real result links as **Sources**, AI summary is labelled as AI-generated. |
| Memory | Language, style, theme, favourites, optional notes; review / edit / clear. |
| Privacy | Keys in `EncryptedSharedPreferences` (Keystore), no message / audio / screen logging, delete chats, delete all data, help + privacy screens. |
| Works without AI key | Yes. Local command parser handles app open, settings open, language switch, screen actions. |

Example commands: `NEXORA, YouTube খুলে দাও` · `Settings খুলে দাও` · `বাংলায় উত্তর দাও` · `এই স্ক্রিনে কোথায় Search আছে বুঝিয়ে দাও` · `একটু নিচে স্ক্রল করো`

## Setup after install
1. Open **Settings** in the app → set API Base URL (`https://api.openai.com/v1` by default), model, API key → Save.
2. (Optional) Brave Search API key for sourced web search.
3. (Optional) Screen assistance: *Assistant Actions → Open Accessibility settings → NEXORA AI → turn on*.

## Build on Termux (debug APK)
```bash
pkg update && pkg install openjdk-17 aapt2 wget unzip git
# Gradle 8.7 (Termux's default gradle may be too new for AGP 8.5)
wget https://services.gradle.org/distributions/gradle-8.7-bin.zip
unzip gradle-8.7-bin.zip -d ~/gradle
export PATH=$HOME/gradle/gradle-8.7/bin:$PATH

# Android SDK (platform android-34 + build-tools 34.0.0) must exist, e.g. in ~/android-sdk
export ANDROID_HOME=$HOME/android-sdk
cp local.properties.example local.properties   # edit sdk.dir

# Use Termux's native aapt2 (Google's aapt2 is x86 and won't run on ARM Termux)
gradle assembleDebug --no-daemon -Pandroid.aapt2FromMavenOverride=$PREFIX/bin/aapt2
```
APK: `app/build/outputs/apk/debug/app-debug.apk` → `termux-open app-debug.apk` to install.

Notes:
* Compose builds are RAM-heavy. Close other apps; `gradle.properties` already limits heap/workers. If it still gets killed, build on a PC or use the included GitHub Actions workflow (`.github/workflows/build.yml`) — push to GitHub, download the APK artifact.
* Unit tests (command parser): `gradle testDebugUnitTest`.
* Android Studio on PC: just *Open* this folder and press Run.

## Architecture
```
domain/    Models, CommandParser (pure Kotlin, unit tested)
data/      SettingsStore (secure keys), ChatStore (local JSON), AiClient, SearchClient
platform/  AppLauncher, SettingsNavigator, VoiceController (STT + TTS)
service/   NexoraAccessibilityService (optional, user-enabled)
ui/        Compose theme, components, screens, navigation
MainViewModel.kt   orchestration
```

## Known limits (by Android design)
* Wi-Fi / Bluetooth etc. cannot be toggled by apps; NEXORA opens the settings screen and **you** change it.
* No always-on wake-word ("Hey NEXORA"): needs a foreground service + continuous mic. Intentionally not included; push-to-talk only.
* Accessibility actions run on the *previous* app: after you confirm, NEXORA moves to background and acts after ~2 s. Some apps block accessibility actions; NEXORA reports "Android accepted the request", never "done", because it cannot verify the outcome.
* Bengali speech recognition / TTS depend on the device's speech services and installed voice data.
* Label-based blocking of sensitive buttons is best-effort, not a security boundary.
