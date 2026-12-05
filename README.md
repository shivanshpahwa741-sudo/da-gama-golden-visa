# Prototype: Da Gama itinerary

Internal review build. Not approved by Magnify. Do not share outside Valence.

## Run it
```bash
cd "/Users/shivanshpahwa/Valence growth partners/Portugal-GoldenVisa/prototype"
python3 -m http.server 5173
```
Open http://localhost:5173/ . Add `?review=1` to open the reviewer notes at load. Paper on the left, one photograph on the right, photo on top on a phone. Fonts load from Google Fonts (Newsreader, Instrument Sans).

## Media (all Magnify's, for internal review only)
Photography and film belong to Magnify Partners. Using them in a Valence-run funnel needs Magnify's permission, and the brochure is marked confidential.

| Path | Source |
|---|---|
| `img/brochure/*.jpg` | Photos extracted from `Brochura___DA_GAMA.pdf` with `pdfimages` (clean originals, no text on them), resized to 1.8 to 2.6k wide. Estate aerial, vineyard, sunset rows, Porto, Editory facade, courtyard, restaurant, lobby, resort, cellar, glass, pour, bottles, grapes |
| `img/brochure/family.jpg` | Brochure page 13, the family photo (666x1000). The video shows the same photo darkened with a watermark, so the PDF original is used. Appears on the family screen and the residence card |
| `img/brochure/person-a.jpg`, `person-b.jpg` | Brochure team page. Pedro Ortigão Correia and João Barata |
| `img/book/p-01.jpg` to `p-22.jpg` | The 22 brochure pages rendered from `Brochura___DA_GAMA_FeYrkTV.pdf` at 1280x720, for the page-turning brochure view |
| `img/pin/*.jpg` | 18 Pinterest pictures for extra views. Not licensed. See `img/pin/README.md` |
| `media/da-gama-film.mp4` | The "overview" video (not a film): Magnify's `DA_GAMA_by_AI.mp4`, an AI-narrated walk through the brochure slides, the autoplay banner on magnify.partners/fund-management/da-gama/. Re-encoded to 720p (8 MB). Text is baked into every frame, so it is used as an optional "Watch the film", not as a background |

The video was swept frame by frame (one every 2.5 s, 100 frames). It is the brochure as slides, so every photo in it already exists in the PDF at higher resolution. Facts it adds: the fund invests in companies that offer wine and heritage experiences and in companies developing hotel units for a local hotel brand, and the brochure claims Portugal is the 4th safest country.

The earlier Unsplash stock and the website's text-overlaid collages were removed.

## Hooks
`window.__dg`: `score(state)`, `brief(state)`, `rowIds(state, result)`, `pathIds`, `nxt`, `go(id)`, `fresh()`, `render`, `openBook()`, `setCur`, `presets`, `state`, `lensOrder`, `lensScores`, `heard`, `prep`, `year`, `heroFor`.

## Pictures and rules added 4 Dec 2026
- `img/villa/*.jpg`: eight photographs from another winery (Quinta da Torre), captioned "illustrative". See `img/villa/README.md`.
- The result page has three picture strips and four full-bleed bands that travel with the scroll (`strip()`, `band()`, `motion()`), and the first screen cycles through ten pictures. The six items of "The full list" are picture tiles; text opens on tap.
- The video is called "the overview", not a film. It is an AI-narrated summary and disagrees with the brochure on fund size (EUR 15M against EUR 30M) and return (">6%" against "6%").
- Never tell a visitor they are not the right fit. No answer ends the tree.
- The Torre de Palma video the user supplied carries another hotel's watermark and is a different property, so no frames from it are used.

## The home page (4 Dec 2026)
- First view is a Nobu-style scroll: a pinned full-bleed hero that dissolves through seven pictures as you scroll, a centred "Da Gama" wordmark, a menu on the left and "Begin" on the right. Minimal text.
- Then picture bands, two travelling strips, a 20-picture mosaic, and the price section. Detail lives only in the price section (tap to open): how the fund works, what it comes with, the Golden Visa, who runs it, the costs, the risks.
- "Begin" starts the question flow. The result page is unchanged apart from its pictures.
- `img/lux/*.jpg` are the vetted pictures (full size) and `img/lux/m/` the 900px thumbnails used in the mosaic. They are crops and mild sharpening of: the brochure, the Quinta da Torre pages (portugalbywine.com and Tripadvisor), Pinterest, and cropped top halves of the Torre de Palma video frames. Wine-brand labels and watermarks were cropped out. None are licensed. All sit under an "illustrative" legend.
- Dropped for quality: every picture under 1,300 px on its long edge as a hero, the "Dinner among the vines" Pinterest image, and the blurry brochure frames. Nothing blurry sits at the ends of a scroll, because it is not on the page at all.
- Claims used: "a team with experience managing funds totalling over €1.3 billion" (magnify.partners). No estate visit is offered. The carry is not quoted because the brochure (30%) and the user's sheet (40%) disagree.

## Home page, Aman-style pass (4 Dec 2026)
The first home was too crowded with pictures. Now: a five-picture pinned hero (380vh), each picture carrying a quiet question that nudges to "Begin the journey" ("Do you want mornings among the vines?", "a cellar with your name on it?", "a second week, by the sea or in the city?", "a European home for your family?"). After it, paper-coloured sections with real paragraphs and one picture each (estate, cellar), three portrait places (Lisbon, Porto and the Douro, the Algarve), one full-bleed family band, the price accordions, and a closing "Begin the journey". No strips, no mosaic, no auto-motion on the home beyond the hero and two parallax bands. Every section ends with a question and a "Begin the journey" link. The result page keeps its strips and bands.

## Trees v2 (5 Dec 2026)
New opening question ("What are you imagining?"), four different trees plus a "looking around" route, one price question, and an ending ("We understand your plan.") with three calls to action and a confirmation screen. See `../10-decision-trees-v2.md`. The review-notes button is removed; the developer panel opens only with `?debug`.

## Copy pass
Home, scene lines, beats and result-page copy rewritten with the copywriting and copy-editing skills. Rules and open flags are in `../10-decision-trees-v2.md`, section "Copy pass".
