# CarHunt — UI review, Dec 1, 2026

Reviewed on a 390×844 phone viewport (light), against
`docs/frontend-system/REVIEW-CHECKLIST.md`. Scores: 0 broken · 1 works but
feels like a website · 2 feels like an app.

## Why the UI felt bad

| Area | Before | Why it hurt |
|---|---|---|
| First screen | 0 | A two-line green banner, a yellow strip and a sort/filter block filled about 45% of the screen before the first car. |
| Navigation | 0 | Five boxy tab buttons sat at the **top**, out of thumb reach. The 5th tab ("Visual") was pushed **off-screen**, so the whole page scrolled sideways (465px on a 390px phone). "FAQ & Help" wrapped onto three lines. |
| Layout and touch | 0 | Sideways scroll on every tab. The Finalists comparison table and the estimator grid also overflowed, and the estimator inputs were 21px tall. |
| Content density | 1 | Each card face carried 7–9 badge-like pills (grade, must-haves, checked date, confidence, price change, plus 4 trait chips), all in competing colours. |
| Type and colour | 1 | It was readable, but "✓ MEETS ALL MUST-HAVES" was set in all caps, and green, steel, amber and lime fills competed on the card face. |
| App-ness | 1 | The manifest and icon were good, but there were no deep links, Back did nothing, `viewport-fit=cover` was missing (no safe areas), and there were no Apple standalone tags. |

## What changed (Dec 1, 2026)

- **Bottom tab bar** with icons (list, star, help, document, image), short labels and a count dot on Finalists. It is fixed above the home indicator on phones, and stays as a top row on desktop. The active tab gets a pill plus colour.
- **Compact app bar.** A 28px logo, the title at 16.5px, a one-line summary, and the stamp as a single quiet amber line.
- **Nothing scrolls sideways.** Tables are wrapped in a scroll box, the estimator grid uses `minmax(0,1fr)`, and the inputs are 44px tall at 16px (no iOS zoom).
- **Quieter cards.** Freshness and confidence now read as one grey text line instead of two pills, "Price changed" is a soft amber chip, and the must-haves badge is in sentence case. The content is unchanged and the owner's per-card freshness rule still holds.
- **Deep links and Back.** `#listings #finalists #help #paperwork #visual` open the matching tab, Back returns to the previous tab, and each tab remembers its scroll position.
- Head: `viewport-fit=cover`, `color-scheme`, and Apple and Android standalone tags.
- `ui-check` passes at 360 and 390px in both colour-scheme modes (the trait chips raise a known 32px warning).

## Next steps (not done, owner's call)

1. **Dark theme.** The owner checks boards at night. It needs a token pass over about 30 hard-coded `#fff` and tint values in the first `<style>` block.
2. **Finalists intro.** The first paragraph is about 120 words. Clamp it to 3 lines or move it under a "Why these three" disclosure.
3. **Filters as a bottom sheet** instead of the inline panel, so a long filter list never pushes the listings down.
4. **`gov.html`** has the same old header style. Give it the app bar and a "Back to CarHunt" button.
5. **The trait chips** could become 40px tall (at the cost of taller cards) to clear the 44px warning.
