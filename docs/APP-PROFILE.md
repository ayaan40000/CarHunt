# CarHunt — app profile (Pocket App System v1.0)

How CarHunt applies the shared frontend system in `docs/frontend-system/`.
Read the system's `README.md` and `MAINTAINING.md` first, then this file. The
content rules (what a card must show, the publish gate, the data stamp) live
in `docs/METHOD.md` and still win on content.

- **Live:** https://ayaan40000.github.io/CarHunt/ (case-sensitive). Installed on the owner's phone as a home-screen app.
- **Stack:** single-file HTML (`index.html`, inline CSS and JS, no build, no framework). `gov.html` is a secondary page linked from the FAQ.
- **Theme:** light only (`color-scheme: light`). The status bar and app bar are deep green `#123524`. A dark theme is a possible future step (see `docs/UI-REVIEW-2026-12.md`).

## Zones

| Zone | Where in `index.html` | Who edits |
|---|---|---|
| SHELL | `<head>` (meta, icons, the first `<style>` block **including the `/* SHELL: Pocket App layer */` block at its end**), the `<header>`, `nav.tabs` buttons, the toolbar and filters markup, and every `<script>` at the bottom, **including `<!-- SHELL: Pocket App script -->`** | UI work only |
| DATA | the cards in `#grid` (`<article class="card" data-…>`), the Finalists strip and cockpits, Visual groups, FAQ and Paperwork text, counts in the tab labels (`Listings (44)`, `Finalists (3)`), `.boardsum`, `.stamp`, the `<title>` date, the footer | Thursday and refresh runs |
| VIEW | `#view-list`, `#view-fin`, `#view-faq`, `#view-paper`, `#view-visual` | adding or reshaping a page |

**A rebuild of `index.html` must carry both Pocket App blocks forward verbatim**, the same way it carries the app-link, manifest and Phase 1/2 scripts (`docs/METHOD.md` → Dashboard UI rules).

## Tokens (role → CarHunt variable)

bg `--bg #eef1ec` · surface `#fff` (`--surface`) · line `--line` · ink `--ink` · ink-2 `--muted` · accent `--green` (actions `--steel` for the Marketplace CTA) · accent-soft `--accent-soft` · warn-soft `--warn-soft` · grade colours: `.card[data-grade^=…]` stripe plus the `.tag.grade` fill (always with the grade text).

The one memorable element is the grade stripe along the top edge of each card.

## Views and navigation

Bottom tab bar on screens under 900px (top pill row at 900px and up). Tab
buttons keep their ids and `onclick="showTab('…')"`. The Pocket App script
adds the icon, the short label and the Finalists count dot at runtime, so
**runs keep writing the plain text labels** (`Listings (44)`, `Finalists (3)`,
`FAQ &amp; Help`, `Paperwork (TX)`, `Visual`), and the full text stays the
button's accessible name.

| Tab | id → view | Deep link |
|---|---|---|
| Listings | `tabList` → `#view-list` | `#listings` |
| Finalists | `tabFin` → `#view-fin` | `#finalists` |
| Help | `tabFaq` → `#view-faq` | `#help` |
| Paperwork | `tabPaper` → `#view-paper` | `#paperwork` |
| Visual | `tabVisual` → `#view-visual` | `#visual` |

There are 5 tabs, which is the maximum. A sixth destination means a **More**
sheet (copy HaulBoard's pattern), or folding it into FAQ & Help.

## Card face (what fits on it)

Title, representative image, price line, **badges** (Grade + Meets all
must-haves; `Checked …` and `Estimate confidence …` render as one quiet text
line; `Price changed` as a small amber chip), the trait chips, the deal line,
and the Marketplace CTA. Everything else goes inside `.card-more`. Never add a
new coloured badge to the face. Add it to the details instead.

## Adding things

- **A listing:** copy a whole `<article class="card">` with **every** `data-*` attribute (`price miles model hybrid aa meets deal pref discount grade body seller rel`), then update the counts in the tab label, `.boardsum`, `#count` text and the footer. Filters read the attributes, so a missing one hides the car.
- **A filter:** a `<select>` or checkbox inside `#filters`, wired into `apply()` and the badge count. Keep 4 checkboxes at most in `.checks`.
- **A page:** see the 5-tab note above.

## Layout rules learned the hard way

- **Never `overflow-wrap: anywhere` or `word-break: break-all`.** In a table they let a column shrink to one letter wide (the Finalists table, Dec 1, 2026). Use `break-word`.
- Table cells with 50+ characters get the `long` class from the shell script, which gives a 13em minimum. Rebuilds keep the `SHELL: Pocket App` blocks, so this keeps working as notes change.

## Checks before push

```bash
node docs/frontend-system/ui-check.cjs        # must end "ui-check: all passed"
```
Then the `docs/METHOD.md` self-checks: HTML parses, JSON parses, page count equals JSON count, and the app-link, manifest, Phase 1/2 and Pocket App blocks are all present.
`WARN tap-target-44` on the trait chips (32px) is known and accepted. They are secondary filters in a wrapped row.

## Never

No purchases, no seller contact, no invented photos or VINs (`docs/METHOD.md`).
No new external scripts or fonts. No raw colours in card markup.
