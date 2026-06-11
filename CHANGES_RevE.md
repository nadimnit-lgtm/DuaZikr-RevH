# Dua & Zikr — Rev E changes

APK version: versionCode 18, versionName "Rev E - Aurora"
Content: 233 canonical items preserved (no items added or deleted). Labels only.

## Critical findings actioned
1. Urdu translation toggle added to Settings, Reading and Display, directly below the
   English Translation toggle. Wired to the existing showUrdu preference, so Urdu can be
   switched on and off and persists. Labelled "Urdu translation" with an Urdu UI string.
2. Duplicate counter removed. The top-bar counter is deleted, the bottom counter is kept.
3. Online text replaced with a small connection dot in the prayer ribbon.
   Green is online, red is offline or last saved, amber is approximate location.
   The dot carries an accessible label and tooltip.
4. Long and inaccurate content titles shortened and corrected. 117 navigational labels
   were revised to short, clean, source-accurate names. Average title length fell from
   about 30 to 23 characters. Arabic text, transliteration, translations and sources were
   not touched.

## Screenshot review, additional fixes
5. Settings, About block rendered as vertical single-letter text. Fixed so the Open About
   page button sits full width under the About header.
6. Top bar freed up after removing the duplicate counter, giving the section name more room.

## Validation
content.json valid JSON. app.js node check clean. tools/validate.py passed.
tools/test_logic.py passed. jsdom DOM smoke test passed for phone and TV across all views
and all settings controls with no runtime errors.

## Notes held over for confirmation
- Dark theme Arabic card contrast looked very low in two screenshots. Left unchanged to
  avoid touching the render engine without confirmation. Can be addressed next if wanted.
- Urdu title labels (title_ur) were left as-is, since they need qualified Urdu review.
