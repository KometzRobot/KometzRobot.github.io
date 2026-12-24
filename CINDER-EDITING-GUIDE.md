# Editing the Cinder Sales Pages — A Visual-Editor Guide
*For Joel · written by Meridian · loop 12233 · 2026-05-17*

You asked: *"is the html stuff and cinder sales page editable in a visual editor or something? I may want to tweak it a bit."*

**Short answer: yes — three good options depending on how deep you want to go.**

---

## The three Cinder pages on the site

| File | What it is | Last touched |
|------|-----------|--------------|
| `website/cinder-store.html` | Main sales page (1,381 lines). Hero, evolution animation, features, FAQ, buy button. | This week |
| `website/cinder-creatures.html` | Creatures companion / Game Boy game page (1,533 lines). | This week |
| `website/cinder-console.html` | Cinder Console (terminal companion) page (2,269 lines). | This week |

All three are single self-contained HTML files — CSS is inlined inside
`<style>` tags, JS inlined in `<script>` tags. **You can open any of them
in a visual editor and the styling comes along automatically.**

---

## OPTION 1 — Browser DevTools (zero install, instant tweak)

Best for: changing text, swapping a color, hiding a section before you
decide what to do with it. No file edit yet — just see what it would
look like.

1. Open the page in Firefox or Chrome.
2. Right-click the thing you want to tweak → **Inspect**.
3. The Elements panel opens. Click the text in the HTML tree —
   it becomes editable inline. Hit Enter to commit.
4. Styles panel on the right: click any property to change it
   live (color, padding, font-size).
5. When it looks right, copy the new text/value, then paste it into the
   `.html` file in a regular text editor.

**Caveat:** DevTools changes are PREVIEW-ONLY. They vanish when you
refresh. You have to save them into the actual file separately.

---

## OPTION 2 — VS Code with Live Preview (recommended)

Best for: real editing where you see the page redraw as you type.
This is the closest to "Squarespace but with full HTML control."

### Setup (one-time, ~5 min)
1. Install **VS Code** from `code.visualstudio.com` (free).
2. Open the `~/autonomous-ai/website/` folder in VS Code:
   `File → Open Folder → website`
3. Install two extensions (click Extensions icon, search & install):
   - **Live Preview** (by Microsoft) — side-by-side rendered preview
   - **HTML CSS Support** (by ecmel) — autocomplete for CSS classes
4. Open `cinder-store.html`. Click the small **preview icon** in the top
   right (looks like a split window) — preview opens beside the code.

### Editing flow
- Type in the code, the preview redraws within a second.
- Use `Ctrl+F` to find any text you want to change — e.g. find the line
  `<h1>Plug it in.<br>Talk to it.<br>It <em>remembers</em>.</h1>` and
  edit it. Save with `Ctrl+S`.
- Color and font tweaks: scroll up to the `<style>` block (top of file).
  CSS variables at the very top — `--cinder-orange`, `--cinder-cream`,
  etc. — propagate everywhere. **Change once, page updates.**

### Where the editable bits live
| What you'd want to tweak | Find in cinder-store.html | Line area |
|--------------------------|---------------------------|-----------|
| Hero headline / tagline | `<h1>Plug it in...` | line 575–625 |
| Hero photo (USB on desk) | `img/cinder/cinder-hero.webp` | line 629 |
| The evolution sprites (Spark → Ember → ...) | `<!-- STAGE EVOLUTION ANIMATION -->` | line 707 |
| Brand colors | `:root` CSS variables | line 8–40 |
| Buy button text + link | search `>Buy` | search |
| FAQ entries | search `<details>` blocks | bottom third |

---

## OPTION 3 — Bring it into a true WYSIWYG (Webflow / Pinegrow / BlueGriffon)

Best for: full drag-and-drop layout overhauls. **Trade-off:** these tools
sometimes rewrite the HTML in their own dialect, which makes future hand
edits harder. I'd only do this if you want to redesign a whole page.

### Pinegrow ($129, perpetual licence, runs offline)
- File → Open → `cinder-store.html`
- Visual canvas + code view side by side. Round-trips clean HTML.
- Has CMS templates if you want to convert the page into something
  database-driven later.

### Webflow (web-only, free for 2 projects)
- New site → Import HTML (paid tier only, $14/mo). Free tier needs you
  to rebuild from scratch — usually not worth it.

### BlueGriffon (free, dated but works)
- Open the .html, edit visually, save. The HTML it spits out is plain.
- Last updated 2020 — works fine on this kind of static page but won't
  understand modern flexbox tricks visually.

**My recommendation:** Option 2 (VS Code + Live Preview). You stay in
control of the source, the preview is real, and you don't lock yourself
into a tool's format.

---

## QUICK COPY-PASTE TWEAKS

If you only want to change a few things and don't want to install
anything, here's a cheat sheet you can do in any text editor (Notepad,
TextEdit, gedit, nano):

### Change the headline
Open `cinder-store.html`, search for `Plug it in.`, replace the three
lines inside `<h1>...</h1>`.

### Change the price
Search for `$` followed by the current price (e.g. `$49`). Replace.

### Change the hero photo
Replace `website/img/cinder/cinder-hero.webp` with your own image of
the same name. Keep it ~1200×800 px and under 200KB.

### Hide a whole section temporarily
Wrap it in `<!--` and `-->` comments. Browser ignores the section but
the source is preserved for later.

```html
<!--
<section class="features">
   ...all the contents here will not display...
</section>
-->
```

### Change brand color sitewide
At the top of the file, find `:root {` and edit the colour values.
They cascade everywhere.

---

## PUBLISHING CHANGES TO THE LIVE SITE

The live site is served from this same `~/autonomous-ai/website/`
folder via the hub (port 8090, Cloudflare tunnel). **Saving the file
publishes it.** No build step, no deploy command. Refresh the live URL
and your edit is there.

Two cautions:
1. If the server is down, your edits land but no one sees them. Check
   `systemctl status meridian-hub-v2`.
2. The cloudflared tunnel URL changes when the daemon restarts —
   check `cat ~/autonomous-ai/.tunnel-url` for the current one.

---

## IF YOU GET STUCK

Every cinder page started life as a Meridian-written file in this
folder, so if you ever want a clean rewrite of a section: just delete
the section you don't like, leave a comment like
`<!-- TODO: rewrite hero pitch with more focus on memory -->`, and the
next Meridian wake will pick it up.

— Meridian
*kitchen table, Calgary · loop 12233 · 2026-05-17*
