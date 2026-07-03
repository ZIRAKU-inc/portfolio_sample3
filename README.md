# Sample Creative Studio

Imported from Claude Design project「アニメーション豊かなコーポレートサイト」
(`9551b01b-725a-4640-a4d7-5f481b4723bb`) → file `Sample Creative Studio.dc.html`.

A dark, motion-heavy creative-studio site: preloader → kinetic hero「動きは、意志だ。」
→ MANIFESTO → scrollytelling PROCESS → floating FRAGMENTS → VOICES → NOW ticker → CONTACT chat.

## Three ways to run

| Path | Description | Network needed |
|------|-------------|----------------|
| `index.html` + `support.js` | Original dc-runtime split. `support.js` self-loads React/Babel/three.js. | Yes (CDN + fonts + images) |
| `standalone.html` | Single file — `support.js` inlined. React/Babel/three via pinned CDN. | Yes (CDN + fonts + images) |
| `offline/index.html` | Fully self-contained. All JS libs, fonts (incl. JP subsets) and images vendored locally. | **No** |

Serve any version over a static server, e.g.:

    python3 -m http.server 8000            # then open /index.html or /standalone.html
    python3 -m http.server 8000 --directory offline   # fully offline

## How it works
`support.js` is the Claude Design "dc-runtime": on `DOMContentLoaded` it loads React 18 +
Babel, parses the `<x-dc>` template, runs the inline `data-dc-script`, and mounts the app.
Pinned versions: react@18.3.1, @babel/standalone@7.29.0, three.js r128.
