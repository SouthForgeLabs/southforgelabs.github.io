# SouthForge Labs website

[![CI](https://github.com/SouthForgeLabs/southforgelabs.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/SouthForgeLabs/southforgelabs.github.io/actions/workflows/ci.yml)

Static website for GitHub Pages, served from the repository root on the `main` branch. The `.nojekyll` file disables Jekyll processing.

## Preview locally

From this directory, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser. Stop the server with `Ctrl+C`.

The site uses only local HTML, CSS, JavaScript, and SVG assets. No build step or external fonts, CDNs, or trackers are required.
