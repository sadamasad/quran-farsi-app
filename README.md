# Quran Farsi — Android Studio Project

A simple Android app that displays the Quran (Arabic, Uthmani script) with a
Farsi translation (Hosein Ansarian), fetched live from the free public
**alquran.cloud** API. No Quran text is bundled in the app itself — it's
pulled from the API each time, so the app stays small and always accurate.

## How to build the APK

1. Install **Android Studio** (free): https://developer.android.com/studio
2. Open Android Studio → **Open** → select this `QuranFarsiApp` folder.
3. Let Gradle sync (it will auto-generate the Gradle wrapper and download
   dependencies — needs internet).
4. Build the APK:
   - Menu: **Build → Build App Bundle(s) / APK(s) → Build APK(s)**
   - Or run: `./gradlew assembleDebug` in a terminal inside the project.
5. The APK will appear at:
   `app/build/outputs/apk/debug/app-debug.apk`
6. Copy it to your phone and install it (enable "install from unknown
   sources" if prompted), or run it directly on an emulator/device from
   Android Studio's Run button.

## Notes

- The app needs an internet connection (it fetches text from
  `api.alquran.cloud`).
- To switch the Farsi translator, edit `FARSI_EDITION` in
  `app/src/main/assets/index.html` (e.g. `fa.makarem` for Makarem Shirazi,
  `fa.fooladvand` for Fooladvand). See available editions at
  https://alquran.cloud/api
- To change the Arabic script style, edit `ARABIC_EDITION`
  (e.g. `quran-simple` for simplified Arabic without full diacritics).
- App icon, name, and colors can be edited in `app/src/main/res/`.
- This project uses a WebView for the reading UI — simple to build on and
  easy to restyle (it's just HTML/CSS/JS in
  `app/src/main/assets/index.html`).

## Why I couldn't hand you a finished .apk directly

Building an APK requires the Android SDK/build tools and a network
connection to fetch Gradle dependencies — my environment here doesn't have
either. Android Studio does all of that for you automatically once you open
this project, and the whole process above usually takes under 10 minutes.
