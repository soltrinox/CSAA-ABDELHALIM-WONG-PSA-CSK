NDCALODGING USB - native media for manual lodging
Rosario v. Orengo, et al. (N.D. Cal.), complaint unfiled as of December 21, 2026

Status: unfiled lodging media. This drive has not been lodged, filed, or served.
Rule: Civil L.R. 5-1(g), manual lodging of native media that cannot be e-filed.

Contents
  01-LODGING-NOTICE-NATIVES/   the seven files named in the Notice of Manual Lodging
                               (two 911 WAV recordings and five SFPD body-worn camera
                               MP4 exports). Filenames are unchanged from the notice.
  02-POLICE-AND-911-RECORDS/   police, CAD, 911, body-worn camera, scene photograph,
                               and police and 911 clerk's transcript records, copied
                               from the plaintiff's local files with filenames unchanged.
  03-HASH-MANIFEST/            SHA256SUMS.txt (one line per file, 161 files),
                               SOURCE-PATHS.txt, IDENTICAL-COPIES.txt, this README.
  04-FILING-PAPERS/            the eleven print-ready court papers (items 01 through 11),
                               copied with filenames unchanged. These papers are unfiled.
                               They have not been lodged, filed, or served.
  05-PAGE-IMAGES/              150-dpi page renders (PNG) of selected pages of items 01
                               through 04 in 04-FILING-PAPERS/, named <item>-p<page>.png.

Each file was copied from the workspace original; the original remains in place.
The SHA-256 digest of every source file was compared with its USB copy before this
manifest was written. All 161 pairs matched.

Verification (macOS or Linux), from the top level of this drive:
  cd /Volumes/NDCALODGING
  shasum -a 256 -c 03-HASH-MANIFEST/SHA256SUMS.txt

Every line should report OK. Paths in SHA256SUMS.txt are relative to the drive root.
On Windows, compare a single file with:
  certutil -hashfile "<path to file>" SHA256
