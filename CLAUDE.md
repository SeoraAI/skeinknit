# skeinknit.com

The marketing site for **SKEIN: Your Knitting Studio** (App Store name; earlier "Skein: Knitting Pattern Design" and "Skein — Knit and Grade"), the iOS and Mac knitwear
grading app. Static HTML served by GitHub Pages from the repository root, with
`CNAME` pointing the apex domain at it.

The app itself lives in a different repository, `SeoraAI/skein-knit-and-grade`.
Nothing here builds, tests, or ships the app. If a request is about screens,
grading, or app behaviour, it belongs in that repository, not this one.

## No build step

There is no framework, no bundler, no package manager, and no test suite. Edit
the HTML and push. Each page carries its own CSS in a `<style>` block in the
head; there is no shared stylesheet, so a palette or type change has to be made
in each file that shows it.

Verify by reading the rendered markup and checking the page at a phone width.
There is no way to run anything here.

| File | What it is |
| --- | --- |
| `index.html` | The whole landing page, styles included |
| `grading.html` | Paid pattern grading service: prices, terms and contact. Its Instrument Serif look is the approved studio style. Photos in `img/grading/` are by Stefan Springman; keep the credit. Do not quote Lakehouse stitch counts, they are unresolved |
| `patterns.html` | Pattern store. The Lakehouse Pullover, the Garter Stitch Baby Sweater and the Garter Brim Earflap Hat stay "coming soon" until each is tech edited and test knit; the comment above it says how to put it on sale. The price must match the checkout. The Lakehouse photos in `img/patterns/` are by Stefan Springman; keep the credit |
| `support.html` | Real contact info. Apple requires the Support URL to lead here, not to the privacy policy |
| `privacy-policy.html` | Must describe what the app actually does |
| `terms-of-service.html` | Terms |
| `img/app/` | App screens (JPEG) and the hero iPad recording (MP4) used on the landing page |
| `og-image.png` | Social card image, 1200x630 |
| `brand/` | Vector logo: S mark, wordmark, lockups, app icon and avatar in ink, chestnut and cream. See `brand/README.md` |
| `robots.txt`, `sitemap.xml` | Crawling |
| `CNAME` | `skeinknit.com` |

## The look

Chosen by Julie on 2026-12-23, and shared with @skeinknit. It is the
marketing look; the app keeps its own palette and type.

- Headlines: Instrument Serif, large and tight, with one italic phrase.
- Labels, body and the wordmark: Inter. The wordmark is caps tracked .42em.
- Base: cream `#F7F0E6`, ink `#2B1F18`, deep chestnut `#5A3424`.
- Bands on the landing page run chestnut `#7A4130`, brick `#8E3F38`, rust
  `#9A4524`, mustard `#C99A2E`, olive `#5F5C33`, straw `#DCC27E`. Cream text
  on the dark ones, ink on mustard and straw.
- `index.html` holds the older app-palette CSS first and the brand look after
  it, under "The brand look". The later block wins.
- Photos of the Lakehouse Pullover are by Stefan Springman. Show them in their
  true colour and keep the credit in the footer.

Device frames (iPad, iPhone, Mac) are pure CSS; the screens inside them are
JPEGs in `img/app/`. `iphone-workspace`, `iphone-grade`, `iphone-pdf-preview`
and `iphone-chart` are the 1.8.1 App Store screenshots; the rest were made
from `Marketing/screenshots-1.6/` in the app repo,
plus `img/app/ipad-grade.mp4`, a simulator recording that plays in the hero
iPad (the poster JPEG shows if the video is missing or motion is reduced).
Rebuild the JPEGs from the app repo when the screens change, never retouch.

## Every claim on this page has to be true

This is the rule that matters most here, and the one most easily broken by a
well-meaning edit.

- **Prices must match App Store Connect.** The page states an annual and a
  monthly price and a trial length. So does the JSON-LD block in the head, and
  so does the pricing section. All three have to agree with what the App Store
  actually charges.
- **Feature claims must match the shipped build**, not the roadmap. The live
  build is 1.8.2 (2026-12-28). Check the App Store listing before adding a
  feature here; work on 2.0 branches is not live. Never claim the app checks
  its own math on launch: those self-checks are `#if DEBUG` only, so no
  downloaded copy runs them.
- **The sample pattern** (`#sample`) quotes The Chestnut Raglan, Skein's own
  free pattern, from `Marketing/portfolio/chestnut_pattern.txt` in the app
  repo. If that pattern changes, change the numbers here. Never put numbers
  from someone else's paid pattern on this site.
- **The free and paid split stated here is a promise.** Row counter, yarn stash,
  gauge tool, pattern library, and one fully graded size are free forever.
- **The privacy policy must match actual behaviour.** It names Mixpanel, says
  analytics are opt-out, and says data stays on the device. If the app's data
  handling changes, this page changes in the same breath.

A third-party site already publishes false claims about Skein. Do not add to the
problem from the official domain.

## Two things that have gone wrong before

- **The App Store button was a dead `href="#"` for ten weeks** while the app was
  live, so every visitor who tried to download it went nowhere. Check that link
  works after any edit to the hero or the calls to action.
- **The Support URL used to point at the privacy policy**, which does not
  satisfy Apple's requirement for reachable contact information. `support.html`
  exists for that reason. Keep it reachable from the footer.

## Structured data and SEO

The head of `index.html` carries a JSON-LD `SoftwareApplication` block plus
Open Graph and Twitter card tags. The description, price, and operating system
in that block are duplicated from the visible page. Change one, change both, or
search results will disagree with the page they link to.

The App Store links keep the old `skein-knitting-pattern-design` slug on
purpose: Apple routes by the numeric id (`id6780070426`), so the old slug
still opens the listing. Change the slug only after checking the new one opens.

`sitemap.xml` lists every page. Add new pages to it.

## Email signup

The signup section embeds a Kit (formerly ConvertKit) inline form as a script
tag that mounts the form where it sits. It is a real form with a real form ID,
not a placeholder. Do not replace it with a `mailto:` link, which is what it
used to be.
