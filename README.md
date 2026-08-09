# Brahman Phone Launcher — Android Studio Project

A native Android launcher app matching the "Brahman Phone" design:
- **Home panel** — live clock/date, app dock, upward swipe opens All Apps
- **Apps panel** (swipe right→left from Home... actually left of Home) — favorites grid
- **Brahman Core panel** (swipe right from Home) — AI assistant shortcuts (ChatGPT, Gemini, Perplexity, Assistant) + live battery/RAM/WiFi readout
- **Quick Controls** (swipe down on Home) — toggle bottom sheet: WiFi, mobile data, Bluetooth, flashlight, auto-rotate, vibrate, hotspot, dark mode, location, brightness slider
- **All Apps drawer** (swipe up on Home) — searchable grid of every installed app on the device, using real icons

## How to build the APK

1. Install **Android Studio** (free, from developer.android.com).
2. Open this folder (`BrahmanPhone/`) as a project — File → Open.
3. Let Gradle sync (Android Studio will auto-download the correct Gradle wrapper the first time — you need an internet connection for this step).
4. Build → Build Bundle(s) / APK(s) → Build APK(s).
5. The APK lands in `app/build/outputs/apk/debug/app-debug.apk`. Copy it to your phone and install (enable "Install unknown apps" for the file manager you use).
6. After install, open the app once. Then go to **Settings → Apps → Default apps → Home app** and select "Brahman Phone".

## Honest limitations (Android OS restrictions, not app bugs)

- **WiFi / Bluetooth / Hotspot / Auto-rotate / Dark mode / Location** toggles open the relevant system settings screen instead of flipping instantly — Android 10+ blocks third-party apps (this includes real commercial launchers too) from silently toggling these for security reasons.
- **Flashlight** and **Vibrate/Ringer mode** toggle for real, directly, with no extra tap — these are allowed.
- **Brightness slider** adjusts the app's own window brightness in real time.
- The **weather** shown in the original design would need a weather API key (e.g. OpenWeatherMap) wired into `HomeFragment` — not included here since it requires you to register for your own free API key.
- App icons in the dock use simple glyph placeholders (✉ ▶ ♫ etc.) rather than downloaded brand icons, to avoid bundling any third-party logos/trademarks. The **All Apps drawer** does show each app's real icon, pulled live from the device.
- To replace the app glyphs with real icons, or wire up live weather, tell me and I'll add it.

## Customizing

- Colors: `app/src/main/res/values/colors.xml`
- Panel layouts: `app/src/main/res/layout/fragment_*.xml`
- App shortcuts / package names: top of each `*Fragment.kt` file in `panels/`
