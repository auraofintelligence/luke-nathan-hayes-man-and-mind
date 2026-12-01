# The Mind Behind the Man

A vivid, source-connected self-portrait of Luke Nathan Hayes. The site moves from one bloke on Minjerribah through his practical work, music, story worlds, relationships, civic experiments, personal Aura and far-horizon questions.

The public site is:

`https://auraofintelligence.github.io/luke-nathan-hayes-man-and-mind/`

## The living index

The homepage centres Luke's canonical horn-torus geometry: 12 rows by 24 columns, exactly 288 outside facets. The eight broad outer rows carry 192 marked facets, enough for every registered document, image, public project and social link to appear at least once. The four cramped rows curling into the horn stay decorative. Website facets use local raster favicons; documents and images have their own numbered icon sequences. Dragging turns the torus, tapping changes the story card below it, and zoom is clamped outside the form. The card's button is the deliberate way to open a source thread.

## Build and check it locally

1. Open a terminal in this folder.
2. Run `npm test`.
3. Start any simple local web server in the folder.
4. Open the local address in a browser.

`npm test` rebuilds all fourteen pages and the facet map, then checks page order, internal links, source references, the eight marked rows, the four quiet rows, raster-only media and the outside zoom boundary.

## Where the story lives

- `data/pages.json` holds the canonical chapter order.
- `data/site-content.json` holds the single-voice story and chapter material.
- `data/facets.json` is generated as the complete 288-facet source map.
- `data/audiences.json` stores suggested visitor routes without hiding any page.
- `sources/register.json` is the working archive and link register.
- `scripts/horn-torus.js` draws and controls the interactive torus.
- `scripts/build.mjs` generates the repeated site structure.

## Media now and later

This edition publishes the i C. infinity ring favicon, a Luke portrait, three music-world images and a speculative visual study already present in Luke's public archive. The *A Protopian Gambit* cover supplied for this project is now part of the artwork rather than a placeholder.

The song choices come from Albums 3, 4 and 5. The 30 October 2026 media update replaces earlier placeholder arrangements with selected portrait lyric-video players and reviewed posters. [The dated media manifest](data/portrait-media-2026-10-30.json) records the published source URLs and media metadata. The song and story page now provides inline playback and a full-size link. Current video availability depends on the linked media source. The [Music Universe](https://auraofintelligence.github.io/i-C-infinity-music-universe/) maintains the broader album catalogue.

## Licence

Original work is covered by the [Strange But True Public Source Licence](LICENCE.md). This is public source, not open source. Third-party material keeps its own terms.
