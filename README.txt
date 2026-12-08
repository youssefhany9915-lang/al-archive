الأرشيف — ملف الوردية الأخيرة
First playable slice. Web build (Godot 4.7.2, gl_compatibility, single-threaded).

WHAT THIS FOLDER IS
A static site. Upload the whole folder as-is. No server-side code, no database,
no build step. index.html is the entry point.

FILES
  index.html                       page + canvas
  index.js                         engine loader
  index.wasm                       engine (39 MB - the big one)
  index.pck                        the game (1.3 MB)
  index.audio.worklet.js           audio thread helper - must be present
  index.audio.position.worklet.js  audio helper - must be present
  index.png / index.icon.png / index.apple-touch-icon.png  icons and loading art

MIME TYPES (the only thing that can break a plain static host)
  .html  text/html
  .js    text/javascript
  .wasm  application/wasm
  .pck   application/octet-stream
Most hosts (Netlify, Vercel, Cloudflare Pages, GitHub Pages, Firebase Hosting)
already serve these correctly. If the page stays on a loading bar, a wrong .wasm
type is the usual cause: add it in the host's headers settings.

NO SPECIAL HEADERS NEEDED
This build is single-threaded, so it does not need COOP/COEP headers. Tested by
serving the folder with `python3 -m http.server` and loading it: the scene ran.
(Serving it from file:// does not work in any browser.)

WHAT MUST BE TRUE ON A PHONE BROWSER
  - WebGL 2. Chrome on Android 8+, Samsung Internet, Firefox on Android: yes.
    iOS Safari 15+ also has WebGL 2, but it is untested here.
  - About 40 MB downloads on first load, then cached by the browser. On a slow
    connection expect a wait with a loading bar; the game itself then runs from
    cache.
  - Sound starts only after the first tap (browsers block audio before a
    gesture). The scene does not need the tap, the audio does.
  - Landscape is not used: the game is portrait-only by design.
  - Tested in Chrome (software renderer, no GPU). Not yet run on a real phone.

REDOING THE BUILD (from the Godot project folder)
  godot --headless --export-release "Web" build/web/index.html
  godot --headless --export-release "Android" build/android/al-archive.apk
Exports take roughly a minute (web) and a couple of minutes (Android) on this
machine, including the wasm link.
