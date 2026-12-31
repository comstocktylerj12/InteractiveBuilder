# eXperience Studio

A prototype of a visual builder for editorial interactives: galleries, charts, maps, data tables, video, 3D models and custom pieces.

This is a public demo. Don't enter classified or sensitive information.

## Run it

It's plain HTML, CSS and JavaScript with no build step. Serve the folder with any web server, for example:

    python3 -m http.server 8000

Then open http://localhost:8000.

## What to expect in this copy

- The sample story, all editing, maps and file reading work in the browser.
- AI suggestions for new stories and Wally Chat need Claude, which isn't connected here.
- Projects save only in the browser you're using.

## Files

| File | What it does |
| --- | --- |
| `app.js`, `app.css` | The builder |
| `renderer.js` | Draws the finished interactives, separate from the builder |
| `geo.js`, `geo/` | The map engine and its data |
| `files.js`, `pdf.js`, `pdf.worker.js` | Read attached files |

## Credits

Map data from [Natural Earth](https://www.naturalearthdata.com/) (public domain). PDF reading by [Mozilla pdf.js](https://mozilla.github.io/pdf.js/) (Apache License 2.0).
