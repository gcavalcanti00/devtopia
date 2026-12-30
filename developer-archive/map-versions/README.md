# Devtopia map-version archive

This is the visual-review and rollback archive for the village map. The [development index](https://github.com/gcavalcanti00/devtopia/blob/main/developer-archive/README.md) explains how these assets and the runtime history fit into the continuing Devtopia project. No public version selector links to this archive; the active page remains at the repository root.

## Artwork lineage

| Stage | File(s) | Role |
| --- | --- | --- |
| Original village art | `assets/casa-exata.jpg` | Original scene reference. |
| Alternate scene base | `assets/village-alternate.jpg` | Earlier alternate village scene. |
| Expanded-map reviews | `assets/village-expanded-review.png`, `assets/village-expanded-review-v2.png` | Early expanded-map explorations. |
| Integrated-scene reviews | `assets/village-integrated-scene-review.png`, `assets/village-integrated-scene-review-v2.png`, `assets/village-integrated-scene-review-v3.png` | Earlier combined village-scene reviews. |
| Integrated scene v4 | `assets/village-integrated-scene-review-v4-final.png` | Previous public integrated scene, kept for rollback. |
| Integrated scene v11 | `assets/village-integrated-scene-review-v11-cleanroute.png` | Clean-route scene with the agreed landmark placements, kept for rollback. |
| Integrated scene v12 | `../../assets/village-integrated-scene-review-v12-blockmeeting-video-reference.png` | Previous scene; BlockMeeting with the modular glass-and-metal architecture. Kept for rollback. |
| Current integrated scene v18 | `../../assets/village-integrated-scene-review-v18-deepmeeting-beside-lounge.webp` | Active scene, single state (~0.50 MB WebP). Same frame as v17. The sunken DeepMeeting cutaway now sits in the lot right beside the BlockMeeting lounge, in front of the tower's right side (bbox x 26.63%–42.05%, y 49.18%–66.67%): three warm-lit levels dug under the lawn, each lower floor wider, wooden stair, meeting table, shelves, work tables, immersion room with pale-cyan AI terminals, only a grass/pavement rim above. The old cottage lot is plain misty hillside with pines and a low stone wall again. The GamerPrise trail now wraps the pit's right bank (markers moved: 1 at 32%/46%, 2 at 43.7%/55.9%, 3 at 36.3%/67.4%). Everything else pixel-identical to v17. The vila reveal card uses `assets/vila/deepmeeting-cutaway-v18.webp`, a crop of this scene. |
| Earlier integrated scene v17 | `../../assets/village-integrated-scene-review-v17-deepmeeting-sunken.webp` | DeepMeeting sunken cutaway under the lawn at the old cottage lot beside the tower. Superseded by v18: the cutaway moved to the lot right beside the lounge, as G.C. marked. Kept in this folder for rollback. Same frame as v16; the lot beside the BlockMeeting tower is closed above ground (misty hillside, low stone wall, flat stone hatch slab flush in the lawn) and the earth is cut open below the ground line to show the sunken DeepMeeting: three warm-lit levels dug under the lawn, each lower floor wider than the one above, wooden stair, meeting table, shelves, work tables and the immersion room with pale-cyan AI terminals. Everything outside the lot is pixel-identical to v16 (tower, lounge, Peter, ZAO, clock house, plaza, trail, balloon, lower-left cutaway house with the bed). Changed area: x 1.85%–17.86%, y 26.01%–63.13%. |
| Earlier integrated scene v16 | `assets/village-integrated-scene-review-v16-deepmeeting-in-place-of-cottage.webp` | First DeepMeeting replacement of the cottage: the cutaway stood upright at building level. Superseded by v17 because the DeepMeeting is underground and must sit below the ground line. Kept in this folder for rollback. |
| Earlier integrated scene pair v13/v14 | `../../assets/village-integrated-scene-review-v13-zao-deepmeeting.webp` (normal) and `../../assets/village-integrated-scene-review-v14-zao-deepmeeting-selected.webp` (selected) | Active scene pair, served as WebP (~0.4 MB each). ZAO Studios integrated between BlockMeeting and the clock house, BlockMeeting lounge extension; the selected state swaps the cutaway house for the underground DeepMeeting under the lounge. PNG masters of the same art: `assets/village-integrated-scene-review-v13-zao-deepmeeting.png`, `assets/village-integrated-scene-review-v14-zao-deepmeeting-selected.png` (kept here for rollback). A crop of the v14 underground is used in `vila.html` as `assets/vila/deepmeeting-cutaway.webp`. |
| Earlier selected-state v13 | `assets/village-integrated-scene-review-v13-zao-deepmeeting-selected.png` | First selected-state attempt: a small pit squeezed between the cutaway house and the plaza. Superseded by v14. |

The filenames are intentionally preserved. Keep the current asset where it is because the active root page references it; do not rename or move archive files without first updating and checking every use.

## Runtime snapshot

- `v04-before-ui-cleanup/index.html.txt` is the exact v04 page source as published before the public version selectors were removed.
- Later runtime changes are preserved in the repository's Git history, including commit [`0da4d08`](https://github.com/gcavalcanti00/devtopia/commit/0da4d08), which removed the public version selector and archived review assets.

Use Git commits for earlier runtime code and this folder for selected visual snapshots. This avoids turning each snapshot into a disconnected site implementation.
