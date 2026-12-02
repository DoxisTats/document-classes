# Document classes – Doxis Business Studio prototype

Clickable prototype of the redesigned **Document classes** area of Business Studio (Configuration › Data model › Document classes), plus the developer handoff.

| Page | File |
| --- | --- |
| Document classes list (select a class, then Edit) | `index.html` |
| Class editor: Dialog tab, dependencies, field properties, Create descriptor, Descriptors tab | `class-editor.html` |
| Developer handoff: behaviour and edge cases from the Business Studio 15 docs and DBS Jira tickets, with example screenshots | `handoff/index.html` |

![Document classes](docs/document-classes.png)

| Dialog tab | Dependencies |
| --- | --- |
| ![Class editor](docs/class-editor-dialog.png) | ![Dependencies](docs/dependencies.png) |

| Create descriptor | Descriptors tab |
| --- | --- |
| ![Create descriptor](docs/create-descriptor.png) | ![Descriptors tab](docs/descriptors-tab.png) |

## Folder contents

```
document-classes/
├── index.html            Document classes list
├── class-editor.html     Class editor
├── js/dc-runtime.js      Runtime that renders the two pages (exported from the design canvas, includes React)
├── assets/avatar.jpg
├── handoff/              Developer handoff page + example screenshots (img/)
├── canvas/               Source boards from the design canvas (.dc.html), for editing there
└── docs/                 Screenshots used in this README
```

No build step. Everything runs from static files; only Google Fonts (Inter) is loaded from the web.

## Add it to the GitHub repository

The folder is made to sit inside the existing prototype repository (`DoxisTats/quick-filters`), next to `index.html` (Agent jobs) and `groups.html`:

1. Copy the whole `document-classes` folder into the root of your local clone (`~/Documents/GitHub/quick-filters`).
2. In GitHub Desktop, commit (“Add Document classes prototype”) and **Push origin**.
3. With GitHub Pages on, the pages are at:
   - `https://doxistats.github.io/quick-filters/document-classes/`
   - `https://doxistats.github.io/quick-filters/document-classes/class-editor.html`
   - `https://doxistats.github.io/quick-filters/document-classes/handoff/`

The side menu links Agents and Groups to `../index.html` and `../groups.html`, so they work inside that repository. In a repository of its own, those two menu links lead nowhere; everything else works.

To open the Document classes pages from Agent jobs and Groups, add this to `NAV_LINKS` in `index.html`, `groups.html` and `groups-large.html`:

```js
'Data model': 'document-classes/index.html', 'Document classes': 'document-classes/index.html'
```

## Run locally

Open with a local web server:

```bash
cd quick-filters
python3 -m http.server 8000
# http://localhost:8000/document-classes/
```

## Keep in sync with the design canvas

The canvas (Claude Design artifact “Business Studio PI12”, page Document classes) is the source. `canvas/Classes.dc.html` and `canvas/Class-editor.dc.html` are copies of its two boards. The pages here are the same files with three changes:

- `./support.js` → `js/dc-runtime.js`
- board links `Classes.dc.html` / `Class-editor.dc.html` → `index.html` / `class-editor.html`
- the canvas avatar image → `assets/avatar.jpg`

After changing the canvas, copy the boards again and repeat those replacements.

## Notes

- All names and data are fictional sample data; no customer data.
- Sample namespaces, value lists and dialog types are placeholders where the real lists aren’t known yet; the handoff page lists only behaviour confirmed by the documentation or Jira.
