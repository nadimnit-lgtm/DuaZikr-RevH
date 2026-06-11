# Dua & Zikr — Rev G changes

APK: versionCode 20, versionName "Rev G - Aurora". 233 items preserved.

## Critical fix (why Rev E and Rev F looked unchanged)
Rev F crashed at startup. buildSettings runs once during boot, before any
settings screen is opened, and at that moment the draft settings object is null.
A new line read a property off that null object, so boot threw and the app fell
back to "Unable to load content". That is almost certainly why the device kept
showing the old Rev D behaviour. This is now fixed and the app boots cleanly on
phone and TV (verified with the headless DOM test).

## Mobile
- Duplicate counter: the top-bar counter is removed; only the bottom counter
  remains. Verified the element no longer exists in the markup.
- Connection status: the ONLINE text is replaced by a small dot. Green online,
  red offline, amber approximate location, with an accessible label. It now also
  updates live on connectivity change.

## Android TV
- Reading cards restored. The Arabic, transliteration, English and Urdu blocks
  now sit in the same cards as the phone layout, instead of bare oversized text.
- Type sizes brought down: bismillah, title and Arabic are no longer extra large.
- Top bar slimmed and the decorative mark dropped; the prayer ribbon is a thin
  strip directly beneath it.
- Previous / Next / Menu buttons are hidden on TV. The D-pad already drives
  navigation (Left and Right move between items, Up and Down scroll long content),
  so the buttons were redundant. A slim progress and counter line remains.
- Settings is now a single scrollable column instead of a 3-column grid. This
  removes the overlap and makes every option reachable in order with the remote.
- Connection indicator on TV is the same simple dot.

## Reading aids restored to Settings and UI
- Tajweed colouring toggle (Qur'anic items), with live preview.
- Waqf and pause signs toggle (was present, retained).
- Waqf legend toggle, which shows the pause-mark guide inside Settings.
- Urdu translation toggle (added in Rev E, retained).

## Verification
node --check clean, tools/validate.py passed, tools/test_logic.py passed,
jsdom DOM smoke test passed on phone and TV across all views and all settings
controls with no runtime errors. Visual TV polish (exact sizing on your panel)
is best confirmed on the device; flag anything off and I will adjust.
