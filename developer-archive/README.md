# Devtopia development index

This folder is the continuity map for the existing Devtopia project. The live site remains the active base; archived material documents how that base evolved and supports review or rollback. It is not a second implementation and is not linked as a public version selector.

## Active project

- **Live village:** [Devtopiaz / Devtopia prototype](https://gcavalcanti00.github.io/devtopia/)
- **Active runtime:** [`index.html`](https://github.com/gcavalcanti00/devtopia/blob/main/index.html)
- **Current visual baseline:** [`village-integrated-scene-review-v13-zao-deepmeeting.webp`](https://github.com/gcavalcanti00/devtopia/blob/main/assets/village-integrated-scene-review-v13-zao-deepmeeting.webp) (normal), with its selected-state companion [`village-integrated-scene-review-v14-zao-deepmeeting-selected.webp`](https://github.com/gcavalcanti00/devtopia/blob/main/assets/village-integrated-scene-review-v14-zao-deepmeeting-selected.webp) (the DeepMeeting carved under the lounge in place of the cutaway house). The original PNG masters are kept in [`map-versions/assets/`](https://github.com/gcavalcanti00/devtopia/tree/main/developer-archive/map-versions/assets) for rollback.
- **Connected pages:** [Ecosystem Directory](https://github.com/gcavalcanti00/devtopia/blob/main/directory/index.html), [Build-your-village](https://github.com/gcavalcanti00/devtopia/blob/main/vila.html), [Partner homescreens](https://github.com/gcavalcanti00/devtopia/blob/main/homescreens.html), [Station](https://github.com/gcavalcanti00/devtopia/blob/main/station/index.html), and the [Portable Workspace v03r01 preview](https://github.com/gcavalcanti00/devtopia/blob/main/station/portable-workspace-v03r01/README.md). Station is reached only through the village bed: the bed opens the Digital space, which carries the Station link; the top bar and Directory no longer link to it.
- **DeepMeeting Hub:** the DeepMeeting sits beside BlockMeeting and is reached through BlockMeeting, not through a separate marker on the map. Since v19 nothing underground is shown: the sunken cutaway and its wording were removed from `index.html` and the reveal card was removed from `vila.html`. The function stays: the legend beside BlockMeeting names the DeepMeeting and its "Enter DeepMeeting" button, plus the in-app menu, open the layered-workspace preview. The earlier `.deepmeeting-hub-marker` experiment (never committed to this repository) is superseded.
- **Current lineage point:** the "resolva" pass on top of v13/v14: DeepMeeting reveal in `vila.html` (separate dock building removed), Station reachable only via the bed, DeepMeeting Hub as the selected BlockMeeting state with its "Enter DeepMeeting" entry, art converted to WebP, Station's inline panorama payload replaced by an external WebP, and homescreens fonts self-hosted in `assets/fonts/`. See the commit history for the exact commit.

The root page is the continuing project surface. Its house computer, shared/person-specific map views, digital-room preview, scene hotspots, and Peter's journey guide belong to this same evolving experience.

## Earlier versions and milestones

Git history is the canonical record for earlier runtime code. The archive keeps selected visual/source snapshots that are useful to compare directly; it does not duplicate every historic site as a separate implementation.

| Date | Milestone | Preserved source |
| --- | --- | --- |
| 2026-12-06 | Initial site assets and navigation; immersive Welcome/full-screen version | [Initial site](https://github.com/gcavalcanti00/devtopia/commit/59aa7dd), [Welcome/full-screen](https://github.com/gcavalcanti00/devtopia/commit/559be2b) |
| 2026-12-07 | First Devtopiaz village/map-workspace concept | [Map workspace](https://github.com/gcavalcanti00/devtopia/commit/a581a0c) |
| 2026-12-09 | Game-style HUD, followed by removal of scene placeholders that did not fit | [HUD](https://github.com/gcavalcanti00/devtopia/commit/515e0e5), [cleanup](https://github.com/gcavalcanti00/devtopia/commit/b08e0b2) |
| 2026-12-10 | First-person digital-space concept; village/Station routing; clickable hotspots; Directory demo; in-app DeepMeeting/BlockMeeting menu | [Digital space](https://github.com/gcavalcanti00/devtopia/commit/131b530), [hotspots](https://github.com/gcavalcanti00/devtopia/commit/29d047f), [Directory](https://github.com/gcavalcanti00/devtopia/commit/bcb82f8), [in-app menu](https://github.com/gcavalcanti00/devtopia/commit/411b1a2) |
| 2026-12-13 | Portable Workspace v03r01 preview added under Station | [Preview addition](https://github.com/gcavalcanti00/devtopia/commit/357bfa5); [its README and status](../station/portable-workspace-v03r01/README.md) |
| 2026-12-18 | Map expansion v04, then removal of the public version selector and archiving of review art; village route and landmarks refined; BlockMeeting updated; bed hotspot made touch-friendly; ZAO Studios added | [v04](https://github.com/gcavalcanti00/devtopia/commit/97d29a4), [archive/selector change](https://github.com/gcavalcanti00/devtopia/commit/0da4d08), [route alignment](https://github.com/gcavalcanti00/devtopia/commit/39444f0), [BlockMeeting](https://github.com/gcavalcanti00/devtopia/commit/d4495e9), [bed/room access](https://github.com/gcavalcanti00/devtopia/commit/f21ded5), [ZAO Studios](https://github.com/gcavalcanti00/devtopia/commit/6a79d71) |
| 2026-12-29 | Interactive build-your-village page (`vila.html`, six draggable buildings saved in the browser; a seventh DeepMeeting dock item was later retired); repository renamed to gcavalcanti00/devtopia; v13 village art: ZAO Studios integrated into the scene, BlockMeeting lounge extension and underground DeepMeeting revealed when the BlockMeeting is selected, share link in `vila.html`, mobile label and Full screen fixes; v14 selected art (DeepMeeting in place of the cutaway house) | [vila page](https://github.com/gcavalcanti00/devtopia/commit/0b3acf8), [v13/v14 update](https://github.com/gcavalcanti00/devtopia/commit/1ced3b9), [v14 selected art](https://github.com/gcavalcanti00/devtopia/commit/e1d2e18) |
| 2026-12-29 | "Resolva" pass: DeepMeeting revealed on BlockMeeting selection in `vila.html` (separate building removed), Station only via the bed (top-bar and Directory links removed, Station link inside the Digital space), DeepMeeting Hub entry inside the revealed legend, v13/v14 art and Station images converted to WebP (PNG masters archived in `developer-archive/`), Station panorama payload externalized (7.7 MB page → ~47 KB), homescreens fonts self-hosted, unused assets removed | See the commit history for this pass |

The complete sequence, including intermediate commits, remains available in the [repository history](https://github.com/gcavalcanti00/devtopia/commits/main/).

## Visual and prototype archive

- **Map-art lineage and rollback files:** [`map-versions/README.md`](https://github.com/gcavalcanti00/devtopia/blob/main/developer-archive/map-versions/README.md)
- **Exact pre-cleanup v04 runtime snapshot:** [`map-versions/v04-before-ui-cleanup/index.html.txt`](https://github.com/gcavalcanti00/devtopia/blob/main/developer-archive/map-versions/v04-before-ui-cleanup/index.html.txt)
- **Earlier portable-workspace preview:** [`station/portable-workspace-v03r01/`](https://github.com/gcavalcanti00/devtopia/tree/main/station/portable-workspace-v03r01)
- **Station PNG masters:** [`station-originals/`](https://github.com/gcavalcanti00/devtopia/tree/main/developer-archive/station-originals) holds the original `station-concept.png` and `station-panorama-360.png` (the panorama that was previously embedded as base64 in `station/index.html`); the Station page now loads the WebP versions in `station/assets/`.

The versioned visual reviews are preserved in their original filenames so existing links and rollback references stay intact. The archived v04 HTML is a snapshot; later runtime history is represented by Git commits.

## Cross-context research note

[`research/interaction-thread.md`](https://github.com/gcavalcanti00/devtopia/blob/main/developer-archive/research/interaction-thread.md) records the current, provisional comparison between the site's verified interactions, Telegram posts 13 and 66, and the user-supplied *Enter the Matrix* screenshot. It separates what the repository demonstrates from what remains an idea or unavailable source.

## Continuity rules for future work

1. Continue from the root site's current base; extend its existing village, house-computer, Station, and Directory structure rather than starting a disconnected replacement.
2. Keep earlier code recoverable through Git history and keep selected visual/source snapshots in this archive. Do not overwrite rollback material to make a new version look cleaner.
3. Do not restore a public version switcher: commit [`0da4d08`](https://github.com/gcavalcanti00/devtopia/commit/0da4d08) deliberately moved review versions out of the public interface.
4. Keep simulated interactions labeled as prototypes until their behavior and connections are real. A click that changes a caption or opens a local preview is not a connected messaging, command, or service integration.
5. Treat the “message/intent → action → response” connection as a research hypothesis, not an approved product specification.
