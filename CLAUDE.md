# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, multi-page marketing website for **Polk & Associates** (a construction / services company). There is **no build step, no framework, no package manager, and no test suite** — just hand-authored HTML, CSS, JS, and image assets served as-is.

Hosting is cPanel/PHP shared hosting (see the cPanel handler in `.htaccess` and `.ftpquota`), so deployment is a file upload (FTP/cPanel), not a CI pipeline. Nothing is compiled — what's in the repo is what ships.

## Running locally

Open any `.html` directly in a browser, or serve the repo root over HTTP so relative asset paths resolve:

```
python3 -m http.server 8000   # then visit http://localhost:8000/default.html
```

`default.html` is the home page (there is no `index.html` at the root).

## Structure & conventions

- **Pages are organized by business vertical**, each in its own top-level directory: `federal/`, `civil/`, `award/`, `Sports_/`, `Commercial construction/`, `Facillities managment/`. Root-level pages (`default.html`, `media.html`, `facilities.html`, `real estate.html`) are the home and cross-cutting pages. Note the directory/file names contain spaces and typos (`Facillities managment`, `Sports_`) — match them exactly in `href`s.
- **Per-project image galleries** live in nested folders, e.g. `Commercial construction/bna/`, `casa/`, `daven/`, `trader/`. Adding a project means adding an image folder plus markup referencing it.
- **Shared front-end assets** live in root `assets/`: `css/style.css` (~2300 lines, the main stylesheet), `js/main.js` (site behavior), and `js/plugins.js` (a ~19k-line vendored bundle of jQuery, GSAP, Owl Carousel, and Bootstrap — do not hand-edit). Subdirectory pages reference these via `../assets/...`; root pages via `./assets/...`.
- **`mainmedia.js`** (root) powers the media page: click-to-navigate via `data-link` attributes and the Owl carousel for media items.

### Asset duplication caveat

`Facillities managment/assets/` is a **separate, divergent copy** of the root `assets/` (its `main.js` and `style.css` differ from root). Changes to shared CSS/JS made in root `assets/` will **not** propagate there. When editing global styles or scripts, check whether the page you're affecting pulls from root `assets/` or this local copy, and update both if the change should be site-wide.

## JavaScript notes

`assets/js/main.js` runs the navbar logo/loader GSAP intro animation **only on viewports ≥1000px** (`window.matchMedia("(min-width: 1000px)")`); below that it's skipped, so test responsive behavior at both widths. It depends on `gsap`, `$` (jQuery), and `owlCarousel` being loaded first from `plugins.js`.
