HYPERTROPHY OS - PHONE VERSION
==============================
This folder is an installable web app (PWA). Once installed it opens from your
home screen like a normal app and works with NO internet.
Your data stays on that phone only (it is NOT synced with your PC).

HOW TO INSTALL (you need internet just once, mobile data is fine)
1. Put this folder online on any free static host (for example GitHub Pages or
   Netlify). Upload all 5 files exactly as they are. The page only contains the
   app itself; your workout data never leaves your phone.
2. On the phone, open that web address in Chrome (Android) or Safari (iPhone).
3. Android Chrome: menu (three dots) > "Install app" / "Add to Home screen".
   iPhone Safari: Share button > "Add to Home Screen".
4. Open it once while online, then it works offline.

IMPORTANT: BACKUPS
Phone browsers can clear saved data. Tap the gear button in the app >
"Export backup" every week or so, and keep the file somewhere safe.
"Import backup" restores it (also works to move data between phone and PC).

UPDATING THE APP LATER (this zip is already set to cache version hos-v3-2) (this zip is already set to cache version hos-v3-2)
Replace index.html online, and change the number in sw.js ("hos-v3-1" ->
"hos-v3-2") so phones fetch the new version.

FILES: index.html (the app), manifest.webmanifest (install info),
sw.js (offline support), icon-192.png and icon-512.png (app icon).
