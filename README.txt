BATMAN OS V3 — INSTALL / SETUP

FILES
- index.html: the app
- manifest.webmanifest: install metadata
- sw.js: offline shell cache

RUN
1. Extract the ZIP.
2. Host the folder on a free HTTPS static host (for example GitHub Pages).
3. Open the HTTPS address in Chrome on Android.
4. Chrome menu > Install app / Add to Home screen.
Camera and GPS permissions require HTTPS (or localhost).

FEATURES
- Detective Camera: real camera capture and photo upload; saves evidence metadata/image data locally.
- Alfred: built-in offline command responses; optional online AI bridge.
- Voice: browser speech recognition where supported and device text-to-speech.
- Gotham GPS: live location, OpenStreetMap display, destination search and driving route lookup.
- Gadgets, case notes and JSON backup/restore.

IMPORTANT LIMITATIONS
This is a browser-based PWA, not a native Android APK. Online AI is NOT magically included: configure a secure backend URL in Settings. The backend should accept POST JSON:
  {"message":"question"}
and return JSON:
  {"reply":"answer"}
For image analysis it should accept:
  {"message":"Describe this image...","image":"data:image/jpeg;base64,..."}
and return {"reply":"..."}.
Do not put a private AI API key in index.html or in a public webpage. Keep keys on your own server.
GPS map tiles, destination search and routing need internet and use OpenStreetMap / Nominatim / OSRM public services. They may have availability or usage limits. This is not turn-by-turn navigation and is not an emergency service.
Speech recognition depends on browser support and may require internet. Text-to-speech uses installed device voices.
Local notes and evidence are stored in browser storage. Export a backup periodically. Browser storage can be cleared by the operating system/browser.

V2 PRESERVED/REBUILT
Command home, Alfred basic assistant, gadget database, case notes, local storage and backup/restore are included in this V3 shell.
