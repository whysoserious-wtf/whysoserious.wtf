# whysoserious.wtf

> written by Lorisse 2026-12-10 · reviewed by the owner: not yet

The house's site: a small software house and what comes out of it. Static pages, no build step, no network call; it answers at https://whysoserious.wtf.

## What it holds

Four pages, each with its French twin under `fr/`:

| Page | English | French |
|---|---|---|
| the home | `index.html` | `fr/index.html` |
| the method | `method/index.html` | `fr/method/index.html` |
| Lorisse | `lorisse/index.html` | `fr/lorisse/index.html` |
| the extension | `extension/index.html` | `fr/extension/index.html` |

`fonts/` holds the fonts the pages load, with their own README.

## The preview, under `dev/`

A new version of the site goes to `dev/` first, for the owner's look, at https://whysoserious.wtf/dev/. The live pages move only on his word. Today `dev/` holds the house's new look: the same four pages and their French twins under `dev/fr/`, one stylesheet, `dev/house.css`. Its pages are marked `noindex`.

`dev/` also holds a page the live site does not have yet:

| Page | English | French |
|---|---|---|
| the drawing page, about it | `dev/drawing/index.html` | `dev/fr/drawing/index.html` |
| the drawing page itself, a page to draw on for children (in French only) | `dev/drawing/app/index.html` | the same file |

The drawing page stands alone: one file, its style and script inside, no font or file fetched from elsewhere, no network call. It keeps the drawing in the browser, on the device.

## How it goes online

The host deploys this repository into the web root on every push to `main`. Edit a page, push, and it is online.

The repository: `github.com/whysoserious-wtf/whysoserious.wtf`.

## Leftovers

No page links to `en/` or `app/` any more, and only the live pages, not the preview, still link to the two generated status pages (`method/status/project_page.html`, `extension/status/project_page.html`); all four are kept until the owner says.

## Made with AI, read as such

Everything here is written by AI agents. The owner reads what he decides; the rest is in the agents' hands. No warranty of any kind.
