# NYSDS Playground

NYSDS Playground is a web app for building and presenting examples of New
York State Design System (NYSDS) components in the browser. You edit
HTML, CSS, and JavaScript for each slide of a deck, the app saves your
decks in that browser, and you share what you build as a URL.

Live site: https://its-hcd.github.io/nysds-playground/

Source: https://github.com/ITS-HCD/nysds-playground

## Quick start

Prerequisites: Node.js 20 or newer.

1. Clone the repository and change into it.
2. Run `npm install`.
3. Run `npm start`.

`npm start` runs the CLI, which starts the dev server on port 5173 and
opens a browser tab. See Use the CLI for other ways to run it.

To run the playground without cloning, run `npx @nysds/playground`. The
npm package doesn't include the NYSDS fonts. See Requirements and
limitations.

## Home page

The bare URL opens the home page: a card for every deck saved in this
browser, each with **Edit**, **Present**, **Duplicate**, **Export**, and
**Delete**. Above the list:

- **New deck** creates a deck named "Untitled" and opens it at once —
  there's no name prompt. The title opens selected for editing, so
  typing replaces "Untitled" right away.
- **Import deck** adds a deck from a JSON file, through a file picker or
  by dragging a file anywhere onto the page. It accepts a deck export or
  a single preset, which becomes a one-slide deck. If the imported id is
  already taken, the copy gets a `-2` suffix.
- **Scratch pad** opens the editor with no deck attached, for trying
  something out before you commit to a deck. See Share, below, for how
  to turn it into one.
- **Restore starter decks** adds back any bundled starter deck that is
  missing from this browser, including one you deleted.
- **Settings** opens the same settings modal as the editor.

## Decks live in your browser

Decks are stored in IndexedDB, in the browser you're using, not as files
in this repository. The JSON files in `presets/` and `decks/` are
starter content: the first time the playground runs in a browser, it
copies them into that browser's store as starter decks (the presets
become one deck called **Component library**), and after that the app
reads only from the store. Each starter deck seeds once per browser, so a
starter you delete stays deleted. A new file in `decks/` seeds once in
every browser after you rebuild, but editing a file, or adding one to
`presets/`, has no effect on a browser that already has that deck —
delete the deck and select **Restore starter decks** on the home page to
get the new version.

Decks do not sync between browsers or machines. Use **Export** on a deck
card, or **Export deck** in the editor toolbar, to download a deck as
JSON, and **Import deck** on the home page to bring it into another
browser.

## Editing a deck

Opening or creating a deck puts you in the editor. The preview fills the
stage, and its own "Result" bar stays hidden — press Cmd+Enter or
Ctrl+Enter, or Cmd+S or Ctrl+S, or use the manual-mode **Update preview**
button, to force a rebuild. The HTML, CSS, and JS editors float in a
drawer over the bottom of the stage. To resize it, drag the divider,
focus the divider and press the up and down arrow keys (Home and End
give the smallest and largest drawer), or pick **Code drawer height** in
Settings. To hide the drawer, select **Hide code** (the code icon in the
slide bar) or press `c`. The same button, now **Show code**,
brings it back, and the playground remembers your choice. The slide bar
along the bottom shows a slide picker in place of a title, grouped the
way your slides are grouped, with the slide count and **Slide settings**
beside it. On the right sit **Add slide**, **Delete slide**,
**Duplicate slide**, **Hide code**, **Previous**, and **Next**. Previous
and Next are disabled at the ends of the deck. On a
phone the bar takes two rows, with the actions on the second. Delete
slide asks first only when the slide has something to lose: code in an
editor, or a title, group, description, notes, version, or editor
setting someone changed.

The toolbar is one row: the NYSDS mark (a link to Home), the deck title,
**Deck settings**, and the **Saved** indicator on the left; the version
selector, **Share**, **Export deck**, **Settings**, and **Present** on
the right. Share, Export deck, and Settings are icon buttons with
tooltips.

Click the deck title to rename it in place, the way a document title
behaves: type the new name, then press Enter or click away to save, or
Escape to cancel. **Deck settings**, the circle button next to the
title, opens a modal for the title, description, the slide list, and
base CSS injected into every slide's hidden head. The slide list has one
row per slide, with the title and group as fields and **Move up**,
**Move down**, and **Remove**. Drag a row by its handle to reorder with
the pointer. Nothing changes until you select **Done**, so a removed
slide can be restored, and closing the modal discards the edits.

**Slide settings** opens the inspector for the current slide: title,
group, description, presenter notes, which of the HTML, CSS, and JS
columns start expanded in the side-by-side layout, and a design system
version to pin the slide to. To reorder slides, use the slide list in
**Deck settings**.

Edits save automatically, 500 milliseconds after you stop typing, with a
brief **Saved** indicator to confirm it. Leaving the editor — selecting
**Home**, closing the tab, or entering presentation mode — flushes
anything still pending first, so nothing is lost.

## Settings

The **Settings** button opens a modal with these controls. Changes apply
immediately, and **Done** closes the modal.

| Setting | What it does |
| --- | --- |
| Dark editor | Switches the code editors between a dark theme, the default, and a light one. The preview always shows the design system as it is. |
| Side by side editors | Switches between the three-column layout, the default, and tabs, which show one file at a time. |
| Editor font size | Small (13px), medium (15px), or large (18px). |
| Update preview | How soon an edit reaches the preview: on every pause in typing, only after a longer pause, or only when you ask. See Preview updates, below. |
| Code drawer height | Small, medium, large, or extra large; the menu shows each one's share of the stage. Dragging the divider sets any height in between. |
| Single-key shortcuts | Turns the single-key shortcuts on, the default, or off. See [Keyboard shortcuts](#keyboard-shortcuts). |
| Show prerelease versions | Includes prerelease versions in the version selector. |
| Reset settings | Clears every remembered setting, back to the defaults. |

Each setting also has a URL query parameter, so a link can open the
playground configured a particular way. A parameter in the URL wins over
a remembered setting.

| Parameter | Values |
| --- | --- |
| `?theme=` | `light`, `dark` |
| `?editors=` | `tabs`, `columns` |
| `?font=` | `small`, `medium`, `large` |
| `?update=` | `typing`, `pause`, `manual` |

## Preview updates

By default, the preview rebuilds 800 milliseconds after you stop typing.
Set **Update preview** to a longer pause (2 seconds) when you want to
keep typing through small mistakes, or to manual to control every
rebuild yourself. Pressing Cmd+Enter or Ctrl+Enter, or Cmd+S or Ctrl+S,
rebuilds immediately in any mode, even in the middle of an edit. In
manual mode, an **Update preview** button appears in the corner of the
preview and reads "Update preview (changes pending)" once you have
unsaved edits.

## Presentation mode

Select **Present** in the editor toolbar, or **Present** on a deck card,
to present a deck. Presenting reuses the same layout: it hides the
toolbar and the slide-editing controls, and requests fullscreen. In
place of the edit-only controls, the slide bar shows, in order, **Edit**
(returns to editing), presenter **Notes**, **Reset slide** (discards this
session's edits to the current slide and reloads what's saved), **Hide
code**, and **Settings** (opens the settings modal without leaving the
presentation), followed by **Previous** and **Next**. Opening a
deck with `?present=1` presents it directly. Escape exits presentation
mode, and leaves fullscreen with it.

Editing while presenting works the same as editing normally, but those
edits are ephemeral: they last only for the browser session, and leaving
presentation mode discards them and restores the saved slide, so a demo
can never damage the deck.

### Keyboard shortcuts

Editing and presenting share one layout, so the same shortcuts work in
both, but where they work differs:

- While presenting, they work anywhere except in a code editor, a text
  field, or a menu.
- While editing, they work when focus is in the slide bar, or when
  nothing has focus, such as right after the page loads. They don't
  fire from the toolbar or the code drawer, so a key pressed there does
  what that control expects.
- Alt plus an arrow key changes slides from anywhere, even mid-edit.

| Key | Action |
| --- | --- |
| Right arrow, down arrow, page down, space | Go to the next slide |
| Left arrow, up arrow, page up | Go to the previous slide |
| Home | Go to the first slide |
| End | Go to the last slide |
| Alt+arrow | Change slides even while the cursor is in an editor |
| `c` | Hide or show the code drawer |
| `e` | Switch between the tabs and side-by-side editor layouts |
| `1`, `2`, `3` | Collapse or expand the HTML, CSS, or JS column (side-by-side layout only) |
| `t` | Switch the editor theme between light and dark |
| `n` | Show or hide presenter notes, when the slide has any |
| Escape | Close presenter notes, then exit presentation mode |

The single-character keys, `c`, `e`, `1` to `3`, `t`, and `n`, can be
turned off with **Single-key shortcuts** in Settings. Speech input can
type a dictated word as keystrokes, and each letter would fire a
shortcut. The arrow keys, Page Up, Page Down, Home, End, Space, Escape,
and Alt plus an arrow keep working either way.

Escape needs two presses while you're mid-edit: the first is caught by
the code editor, and the second reaches presentation mode.

When a button has keyboard focus, Space presses that button instead of
changing slides. The arrow keys still change slides. On the drawer's
divider and on the tabs of the tabbed editor, the arrow keys, Home, and
End stay with that control.

## Accessibility

The playground aims to meet WCAG 2.2 AA. A few behaviors are worth
knowing if you use a keyboard, a screen reader, or speech input:

- **Code editors.** Tab stops on each editor without entering it. Press
  Enter to start editing, where Tab indents. Press Escape to stop
  editing, then Tab to move on. Each editor is named after its file, for
  example "HTML editor".
- **Slide bar.** Pressing **Previous**, **Next**, or another slide bar
  button from the keyboard keeps focus on that button, so you can press
  it again. A slide change, a hidden or shown code drawer, and other
  results without visible feedback are read aloud.
- **Presentation mode.** Entering it moves focus to the slide bar and
  announces the deck and slide. Leaving it returns focus to **Present**.
- **Speech input.** Every icon button's name starts with the word its
  tooltip shows, so you can say what you see, such as "click Hide code".
  To keep dictation from triggering shortcuts, turn off the
  [single-key shortcuts](#keyboard-shortcuts).
- **The preview.** The code drawer covers the bottom of the preview.
  When you tab to something in the preview that's behind the drawer, the
  preview scrolls it into view above the drawer, and keeps it there if
  the drawer or the window changes size. When a slide's content reaches
  behind the drawer, the preview adds room past the end of the slide, so
  you can scroll the rest of it into view with the mouse, a trackpad, or
  the keyboard. Nothing on the slide moves. Content pinned in place, such as an open modal dialog,
  can't scroll; to reach it, hide the drawer or make it shorter, as
  described in [Editing a deck](#editing-a-deck).

## Share

**Share** on a deck offers two links.

| Link | What it does |
| --- | --- |
| Copy link to this slide | A `?deck=<id>#preset=<slideId>` URL. Opens the same slide, but only in a browser that already holds this deck. |
| Copy standalone link | A `#code=<compressed JSON>` URL that carries the current HTML, CSS, JS, and version. Opens anywhere, in the **Scratch pad**. |

On the scratch pad, Share always copies a standalone link, and a
**Save as deck** button turns the current code into a new deck named
"Untitled" — the same no-prompt, select-to-rename behavior as **New
deck**. Opening a standalone link, or a bare `#preset=` link with no
`?deck=`, lands on the scratch pad; a bare URL with neither opens Home.

## Use the CLI

Installing dependencies also installs a `nysds-playground` command,
runnable through `npx nysds-playground` or the `npm start` and
`npm run present` scripts. Outside a clone, `npx @nysds/playground`
runs the same command from the published package.

| Command | What it does |
| --- | --- |
| `nysds-playground` | Start the dev server and open Home. |
| `nysds-playground --deck library --preset button` | Open a specific slide in a deck already saved in this browser (a starter deck is seeded on first run). |
| `nysds-playground --deck library --present` | Present a deck. |
| `nysds-playground --html demo.html --css demo.css` | Open the scratch pad with local files loaded into the editors. |
| `nysds-playground link --html demo.html` | Print a shareable URL for a local file without starting a server. |
| `nysds-playground link --html demo.html --base https://its-hcd.github.io/nysds-playground/` | Print a link to the published site instead of a local server. |
| `nysds-playground --built` | Serve the production build in `dist/` with `vite preview`, instead of the dev server. |
| `nysds-playground --help` | List every command and flag. |

Other flags: `--js <file>`, `--version <v>` (used with `--html`,
`--css`, or `--js`; defaults to `latest`), `--dark`/`--light` and
`--columns`/`--tabs` (dark and columns are the app's own defaults, so
these are most useful to override a remembered setting), `--font
small|medium|large`, `--update typing|pause|manual`, `--port <n>`,
`--no-open`, and `--base <url>` (the origin `link` builds the URL
against). `bin/cli.mjs` is the source of truth for every flag; run
`nysds-playground --help` to see it.

`--deck <id>` and `--preset <id>` only work for a deck already in the
browser that opens the link — a bundled starter (seeded automatically on
first run), or one you created or imported earlier.

Run `npm link` from the repository to make `nysds-playground` available
globally on your machine.

### For Claude and other agents

To see a snippet render, write it to a file and run
`nysds-playground --html snippet.html`. To hand someone a URL instead of
opening a browser, run `nysds-playground link --html snippet.html` and
share the printed link. Either one opens the scratch pad, so it never
touches a saved deck.

Build slides from NYSDS components first, then utility classes, then
tokens, as [Build slides with the design system](presets/README.md#build-slides-with-the-design-system)
explains with an example.

## Starter decks and presets

`presets/*.json` and `decks/*.json` are starter content, bundled at
build time and used only to seed a browser's deck store — see Decks live
in your browser, above. `presets/` becomes the **Component library**
starter deck, one slide per file. Each file in `decks/` becomes its own
starter deck.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Short name shown in the slide list. |
| `description` | string | yes | One sentence shown as the presentation caption. |
| `html` | string | yes | Body markup only. |
| `css` | string | yes | Custom styles, or an empty string. |
| `js` | string | yes | An ES module script, or an empty string. |
| `group` | string | no | A section label shown in the caption. |
| `notes` | string | no | Presenter notes, shown when you press `n`. |
| `version` | string | no | An NYSDS version to pin this slide to. |
| `editors` | string array | no | Which columns to expand in the side-by-side layout, for example `["html", "css"]`. Columns left out start collapsed. Applies to that slide only; a slide without it shows the columns you chose. Ignored in the tabs layout. |

Name preset files `NN-slug.json`, for example `02-alert.json`. The
numeric prefix sets the display order. Name deck files `<id>.json`, for
example `customizing-components.json`; the filename becomes the starter deck's
id, and each slide inside the deck's `presets` array needs its own `id`.

The fastest way to build either is to shape it in the running app and
use **Export deck**, since there's no separate build step for starter
content.

- For a deck, create one in the app, add and edit its slides, then
  **Export deck**. The download already matches the `decks/<id>.json`
  shape — move it into `decks/` and rebuild.
- For a single preset, build a one-slide deck (the **Scratch pad**'s
  **Save as deck** button is the fastest way in), **Export deck**, then
  take the one object out of the downloaded file's `presets` array,
  drop its `id`, and save the rest as `presets/NN-slug.json`.

After you rebuild, a new deck file seeds once in every browser,
including this one. A new preset reaches a browser that already has the
**Component library** deck only after you delete that deck and select
**Restore starter decks**. Check every icon name you use against
the list at https://designsystem.ny.gov/components/icon/, mirrored in
`src/icon-names.ts` and enforced by `npm test`. See `presets/README.md`
for the full authoring guide, including the deck format and a worked
example.

## Configure for another design system

All of the design-system-specific configuration lives in
`src/playground.config.ts`: the package names and dist paths to load, the
CDN base, the versions API, the default version, fallback versions, and
optional extra head HTML for fonts. To point the playground at a
different design system, edit that file and replace the contents of
`presets/` and `decks/`, the starter content new browsers seed from.

## Deploy

### GitHub Pages

A push to `main` runs `.github/workflows/deploy.yml`, which builds the
app and deploys `dist/` to GitHub Pages.

Before the first run can succeed, enable Pages with source "GitHub
Actions" on the repository:

```
gh api -X POST repos/ITS-HCD/nysds-playground/pages -f build_type=workflow
```

Because Vite's `base` is set to `./`, the build works whether Pages
serves it from a project path such as `/nysds-playground/` or from a
custom domain at the root.

### Google Cloud Run

Deploy the included `Dockerfile` directly from source:

```
gcloud run deploy nysds-playground --source . --region us-east4 --allow-unauthenticated
```

For a team-only deployment, replace `--allow-unauthenticated` with
`--no-allow-unauthenticated` and put the service behind Identity-Aware
Proxy or an internal load balancer.

### npm

`npm publish` publishes `@nysds/playground`. The `prepublishOnly` script
runs the tests and the build first, and the `files` list keeps the
fonts out of the package. Bump `version` in `package.json` before you
publish.

### Any static host

Run `npm run build` and upload the contents of `dist/` to any static
file host or CDN.

## Architecture

The live preview runs on
[`playground-elements`](https://github.com/google/playground-elements),
which loads your code into a sandboxed iframe served from a separate
origin (unpkg.com hosts the playground service worker). Because the
preview never shares an origin with the playground itself, it's safe to
load arbitrary code from a share link without exposing the rest of the
page. The app has no backend: your decks live in IndexedDB in your own
browser, and all NYSDS assets load from jsDelivr at request time.

## Requirements and limitations

- The browser needs network access to `cdn.jsdelivr.net`,
  `data.jsdelivr.com`, and `unpkg.com`. Without it, the preview and
  version selector don't work.
- Decks live in IndexedDB and don't sync between browsers, devices, or
  private-browsing sessions. Export a deck before you clear site data or
  switch machines, and Import it wherever you need it next.
- The NYSDS fonts (Proxima Nova and D Sari) ship in `public/fonts/` in
  this repository and on the live site, and load in both the app and the
  preview there. They are licensed for New York State use only. Don't
  reuse them outside NYS projects. The npm package leaves them out. The
  app still asks for the same font families, so when you run the
  package on a computer that has Proxima Nova and D Sari installed, the
  browser uses those. Otherwise it falls back to system fonts. To serve
  the fonts from a package install, copy the bundle into
  `node_modules/@nysds/playground/public/fonts/`.
- The preview runs on a different origin, so any host that serves the
  playground has to send permissive CORS headers for `fonts/`. GitHub
  Pages does, and `nginx.conf` does for the container. In local
  development, Chrome blocks the preview from fetching `localhost`,
  because the preview is a public origin asking for a local network
  resource, so the preview falls back to system fonts until you deploy.
  The app itself still shows the fonts.
- The preview relies on service workers, and the deck store relies on
  IndexedDB, so the playground needs a browser that supports both. Every
  current major browser does.
