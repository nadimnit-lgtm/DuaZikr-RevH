# Build Steps — Personal Enhancement 04 Final

Date: 10-Jun-2026

## Local build

1. Extract the revised ZIP.
2. Open terminal at the project root.
3. Run:

```bash
chmod +x ./gradlew
./gradlew clean
./gradlew assembleDebug
```

4. Debug APK output path:

```bash
app/build/outputs/apk/debug/app-debug.apk
```

## GitHub Actions build

1. Upload the revised project to GitHub.
2. Keep the `.github/workflows/build-apk.yml` file in place.
3. Open the repository Actions tab.
4. Run the APK workflow manually or push a commit.
5. Download the generated APK artifact from the completed workflow run.

## Validation commands

```bash
node --check app/src/main/assets/app.js
python3 tools/validate.py
python3 tools/test_logic.py
```

## Notes

The app remains offline-first. Internet is not required for normal packaged content reading. Prayer time online lookup is optional and falls back to packaged/cached behavior where applicable.

## Latest Visual Fix Note — 10-Jun-2026

The overlap-fix package includes regenerated previews in `PREVIEW_SHOTS/`. Use these updated images, not the earlier preview set.
