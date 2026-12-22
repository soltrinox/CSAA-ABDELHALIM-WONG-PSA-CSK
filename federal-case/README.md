# Federal Case Filing & Lodging Package (`Rosario v. Orengo, et al.`, N.D. Cal.)

Status: Unfiled draft / lodging media mirror prepared December 21–22, 2026.

## Contents

- `01-LODGING-NOTICE-NATIVES/` — Native 911 `.wav` recordings (`ABDELHALIM-911.wav`, `HIT-RUN-911.wav`). The 5 SFPD body-worn camera `.mp4` exports (133–347 MB each, exceeding GitHub's 100 MB per-file repository limit) are hosted unmodified in the GitHub Release [`federal-case-media`](https://github.com/soltrinox/CSAA-ABDELHALIM-WONG-PSA-CSK/releases/tag/federal-case-media).
- `02-POLICE-AND-911-RECORDS/` — Police, CAD, 911, body-worn camera stills, scene photographs, and clerk's transcript records.
- `03-HASH-MANIFEST/` — `SHA256SUMS.txt` (161 files), `SOURCE-PATHS.txt`, `IDENTICAL-COPIES.txt`, and `README.txt`.
- `04-FILING-PAPERS/` — The 11 court filing PDFs (`01` through `11`, including `02-INDEX-AND-EXHIBITS-1-THROUGH-30.pdf`).
- `05-PAGE-IMAGES/` — 150-dpi PNG renders of selected pages of items `01` through `04`.

## Unmodified Body-Worn Camera Videos (GitHub Release `federal-case-media`)

Download the 5 unmodified `.mp4` files from [`releases/tag/federal-case-media`](https://github.com/soltrinox/CSAA-ABDELHALIM-WONG-PSA-CSK/releases/tag/federal-case-media) and place them into `01-LODGING-NOTICE-NATIVES/` (keeping original filenames):

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `Final-210079556_traffic_accident-Officer_Thompson_#970-CLETS_Redactions.mp4` | 301419087 | `9f4d493e29b558ab646aa6863a993afd41db91b513a974cb027db25a95b74ee5` |
| `Final-210079556_Vehicle_Collision_With_Injury-Officer_Orengo_#1931-CLETS_Redactions.mp4` | 268308480 | `dfb6e1a6901b80bfecf4389f44c222e6591b02e2fc42d076ed72014f42d9f35b` |
| `Final-210079556_Vehicle_Inury_Collision-Officer_DeLeon-Garcia_#1825-CLETS_Redactions.mp4` | 364151783 | `42f1f9192c041f04fc10e6e8da0acb030b0d6e5b2684109d2acd7a05b69390bc` |
| `Final-Case210079556_Vehicle_Collision_With_Injury-Officer_Fernandez_#1118-CLETS_Redactions.mp4` | 139828122 | `2b0ef4ad6285df62025ce5e7ad8c70c6ffb144fc5a982dec5858e1a6c074585a` |
| `Final-210079556_Vehicle_Accident_With_Injury-Officer_Martinez_#1602-CLETS_Redactions.mp4` | 300661423 | `1a2c0e79038af9353bfb4cded42ea89e7c713e9a37fae44ff334b9573941a823` |

## SHA-256 Verification

```bash
cd federal-case
shasum -a 256 -c 03-HASH-MANIFEST/SHA256SUMS.txt
```
