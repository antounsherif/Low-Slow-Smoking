# Antoun's Smokehouse — notes for Claude

Single-file iPhone home-screen web app (`index.html`), served by GitHub Pages from `main`.
Owner: Sherif. Pushing to `main` publishes it. Sister app: `antounsherif/pizza-dough-planner` (Pizzeria da Antoun); same shell, styles and rules.

## Every release (required)
1. Bump `APP_VERSION` in `index.html` and `VERSION` in `sw.js` to the same new value (1.0 → 1.1 …; sw.js uses 'v' + it, e.g. `v1.1`).
2. Add an entry at the TOP of `RELEASES` in `index.html`: `{v, date:'D Mon YYYY', title, notes:[[emoji,'one short line'], …]}`.
3. Test with Playwright (Chrome at /usr/bin/google-chrome, 390×844 touch viewport), then commit and push.

## Style rules from Sherif
- No explanatory paragraphs or hint text; the UI should be self-explanatory.
- Cook Day must fit one iPhone screen without scrolling (step card above the bottom tab bar); arrows and the See all steps / Add to Calendar / ↺ row stay pinned (fixed, using --tabH).
- Any tip that fits a particular step goes on that step as `tip:` (💡 toggle on the card), not in a general list. Tips & Log shows the Longhorn quick reference plus every step tip.
- Sherif's own smoking tips/recipes go into the matching step `tip:` or the MEAT data; the in-app "My rules" notes are where he jots them first.
- Work on `main` only.

## Structure
- Four tabs (internal view ids kept from the pizza app; Sherif chose 4 tabs, no separate Recipes tab): My Pit (`kitchen`, K, `smPit`: flow mode, charcoal, woods kept, spritz, hold, fire-up time), Cook Plan (`plan`, S, `smPlan`; `S.items` = up to 4 meats `{id,kg,racks,wrap,rest,sty}`, one shared pit temp), Cook Day (`bake`, ticks `smDone`, timers `smTimers`), Tips & Log (`journal`: quick reference, My rules `smNotes`, cook log `smLog`).
- Styles: `STY` (Sherif's way = `mine`, using the meat's own `prep`/`rub`, plus authentic regional styles with rub % of weight, marinade/sauce per kg, bark, wood, serve). Each meat lists its styles in `st`. Tips & Log has a Recipes section built from `STY`.
- Mixed cooks: every meat finishes for the same eating time. With poultry plus low-and-slow meat, the low meats are pulled first, the pit is cranked to 160°C (`ck` step) and the birds go on last. In multi-meat cooks, step keys get a `-<meatId>` suffix.
- Cook time model: hours per kg (or per rack for ribs) at 120°C grate, × 60/(T−60) for other pit temps, × wrap factor, × weather/wind factor; ±15% range, schedule planned on the slow end (extra time becomes hold).
- Add to Calendar exports the night-before prep (`sn`) and Light the chimney (`lt`).
- App shell: `html` never scrolls, `body` is the scroller. Scroll with `document.body.scrollTo`.
- Don't put a `data-v` attribute on body/containers: `[data-v]` is the tab-switch click selector.
