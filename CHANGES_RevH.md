# Dua & Zikr — Rev H changes

APK: versionCode 21, versionName "Rev H - Aurora". 233 items preserved.

## Headline change: two separate stylesheets
The reading layout is no longer one file with competing rules. It is now split:

- app.css   — phone and tablet only. Every TV rule has been removed from it, so
              nothing in it can affect the TV any more. This is the sheet you said
              is almost ready.
- app-tv.css — a new, TV-only stylesheet that owns the entire ten-foot layout.

index.html loads app.css always, and loads app-tv.css only when the device is a
TV (same detection the app already uses). On a phone, app-tv.css never loads; on
a TV, it is the single source of layout. Verified: phone loads only app.css, TV
loads both.

The TV sheet is adaptive. Sizes are written with clamp() and viewport units, so
the layout scales itself across 720p, 1080p and 4K instead of fixed pixel values
tuned to one screen.

## What the TV layout now does
- Reading content sits in cards (Arabic, transliteration, English, Urdu), the
  same idea as the phone, centred and scaled for distance viewing.
- Bismillah, title and Arabic are sized sensibly, not extra large.
- Thin top bar with the decorative mark dropped; prayer ribbon is a slim strip.
- Previous / Next / Menu are hidden, because the D-pad already navigates
  (Left/Right move items, Up/Down scroll long content). A slim progress and
  counter line remains at the bottom.
- Settings is a single scrollable column, so the remote reaches every option in
  order. This removes the overlapping-cards problem from your TV photo.
- Connection status is a small dot (green online, red offline, amber approximate).
- D-pad focus rings are bright and visible from the sofa.

## Carried over and intact
- Mobile: single bottom counter, connection dot instead of ONLINE text.
- Settings reading aids: Tajweed, Waqf signs, Waqf legend, Urdu translation.
- The Rev G boot-crash fix.

## Verification
node --check clean; tools/validate.py passed; tools/test_logic.py passed; jsdom
DOM smoke test passed on phone and TV across all views and settings with no
runtime errors; wiring test confirms app-tv.css loads only on TV. Exact on-panel
sizing is best confirmed on your TV; tell me anything that looks off and I will
adjust the TV sheet alone, with no risk to mobile.
