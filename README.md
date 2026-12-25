# shortshot-site

Support, FAQ, and privacy policy site for ShortShot, an iPhone silent camera app built for Apple Shortcuts.

Published at <https://kenjitayama.github.io/shortshot-site/>.

Plain static HTML and CSS with no build step. Japanese pages live in `ja/`, English pages in `en/`; keep the two in sync when editing.

## Preview locally

Run this from the parent directory of the repository, so the site is served under the same path as on GitHub Pages:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/shortshot-site/>.

`404.html` uses absolute `/shortshot-site/` paths because GitHub Pages serves it for missing URLs at any depth. Every other page uses relative paths.
