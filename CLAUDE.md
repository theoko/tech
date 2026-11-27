---
project: tech
type: static-site
url: https://theoko.github.io/tech/
status: live
---

# tech: Boston → Bay plan page

A single hand-written `index.html` served by GitHub Pages from `main`, with no build step. The page argues for Silicon Valley from first principles (P1–P5), names one factual input (where AI companies are headquartered), and tags each of the five plan stops with the principle it follows from.

## NON-NEGOTIABLES
- **Public page.** No visa or immigration status, contact details, application-campaign numbers, side projects or ventures. Keep the scan in step 3 of "Change and deploy" clean.
- **Every claim traces to a principle (P1–P5) or a checkable fact.** No unexplained targets or numbers. The one computed number is the Boston–SF great-circle distance, 2,693 mi.
- **Commit identity:** 12663867+theoko@users.noreply.github.com.
- **Secrets:** none. The page has no keys, no backend and no analytics.

## Change and deploy
1. Edit `index.html`.
2. Screenshot at 1440 and 390 with `~/tech-site-build/shoot.js` against a local `python3 -m http.server`.
3. Scan for visa, contact and side-project terms with grep.
4. Commit and push.
5. Fetch the live page and compare its hash with `index.html`.
