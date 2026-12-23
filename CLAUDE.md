## Design: Cutaway

Use the Cutaway design system for every UI, page, slide and doc in this repo.
Files: `cutaway/tokens.css`, `cutaway/cutaway.css`, pictures in `cutaway/art/`.

Setup
- Load tokens.css, then cutaway.css. Put class `ct` on the root element.
- Set `data-theme` on <html>: midnight (default), espresso, forest or paper.
- Use the `ct-` classes before writing new CSS. New CSS uses tokens, never raw hex.

Loud or calm
- Collage (torn paper, stickers, cut letters, mountain and sun) goes in heroes,
  covers, posters and page edges only. Never behind text or controls.
- App screens, forms, tables and dashboards: no collage. Use ct-panel.

Look
- Headlines: Oswald 700, Title Case, at least twice the size of body text.
- Body: Onest. Code, values and diagram labels: IBM Plex Mono.
- One pink main button per screen. Sharp 4px corners. Hard shadows, no blur.
- Uneven grids (7 and 5 columns). No three equal cards, no cards in cards.
- Diagrams: thin lines, circle nodes, mono labels that state true facts.

Mountains
- Default picture: `art/mountains/matterhorn.png` with the pink sun and a tiny climber.
  Other peaks and climber positions are in `art/mountains/mountains.json`.

Never
- Orange, purple-blue gradients, emoji icons, glass blur, grey text under 14px,
  01/02/03 numbering, fake stats, fade-in on every scroll, slogans.

Check before finishing
- Text contrast is 4.5:1 or better in the chosen theme.
- Works at 360px wide and by keyboard. Focus is visible.
- Bulgarian text renders in the same font. Set lang="bg" on it.
- prefers-reduced-motion stops all movement.
- Sample data is labelled as sample.
