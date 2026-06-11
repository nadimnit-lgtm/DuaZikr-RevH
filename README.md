# Dua & Zikr — Version 00 Rev A Personal

Personal-use Android APK project for daily duas, azkar, salawat, istighfar, kalimas, Qur’anic duas, Waqf support, Tajweed foundation, Android TV reading, phone/tablet reading, and offline-first bundled content.

## Release Direction

This revision is for personal APK sideloading only. Google Play release scope, signed AAB generation, Play Console data safety, Play listing assets, content rating, closed testing, and production rollout are intentionally excluded.

## Current Package

- App name: Dua & Zikr
- Version label: Version 00 Rev A Personal
- Android root: `AzkarTvDisplay/`
- Main package: `com.ahmed.azkartv`
- Build target: debug APK through GitHub Actions
- Content architecture: canonical items with `sectionRefs`
- Rotation timer: unchanged from accepted baseline settings
- Audio: not included

## Main Capabilities

The app loads bundled Islamic content offline through a hardened WebView using `https://appassets.androidplatform.net`. Phone and tablet layouts support swipe navigation and card sharing. Android TV mode keeps a clean reading screen with D-pad navigation. Prayer-time display avoids silently showing an incorrect Riyadh fallback when accurate location or saved city data is unavailable.

## Verification Notes

`VERIFICATION_LOG_RevA_Personal.md` and `.csv` provide item-by-item review status for the 229 source records received in the uploaded baseline package. Confirmed fragmented entries were corrected using Qur’an and hadith sources. Items not fully checked to the two-source threshold remain marked for review rather than being presented as fully verified.

## Build

```bash
chmod +x ./gradlew
python3 tools/validate.py
python3 tools/test_logic.py
node --check app/src/main/assets/app.js
./gradlew :app:assembleDebug
```

The debug APK output path is:

`app/build/outputs/apk/debug/app-debug.apk`

## GitHub Actions

The workflow is located at:

`.github/workflows/build-apk.yml`

The workflow validates JSON, runs content validation, runs logic tests, checks JavaScript syntax, confirms audio-free fields, builds `:app:assembleDebug`, and uploads the debug APK artifact. Release signing, AAB creation, and Google Play deployment are not part of this revision.
