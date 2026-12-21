# mushaf-warsh-data

Data packs for the **مصحف ورش** app ([mushaf-warsh](https://github.com/messaoudzahi/mushaf-warsh), private source repo). The app contains no mushaf pages: on first launch it reads `catalog.json` from this repository and downloads the edition the user picks.

## How it is served

- **`catalog.json`** lives on the `main` branch and is read by the app from
  `https://raw.githubusercontent.com/messaoudzahi/mushaf-warsh-data/main/catalog.json`.
  It lists the editions (`id`, `name`, `version`, `size`, and an absolute `url`).
- **The edition zips are GitHub Release assets**, one release per edition-version, tag `<id>-v<version>`
  (e.g. [`asbahani-v2`](https://github.com/messaoudzahi/mushaf-warsh-data/releases/tag/asbahani-v2)).
  Release assets allow up to 2 GB and stay out of git history, so cloning this repo stays fast and a
  higher-quality pack can grow past the old 100 MB raw-file limit. Each edition's `url` in `catalog.json`
  points straight at its release asset. (The app is native only, so these assets need no CORS headers —
  which is also why they can't be downloaded from a browser; neither GitHub Releases nor archive.org
  send CORS on the binary, so the web build loads but cannot fetch a pack.)
- **Backup:** `asbahani.zip` is mirrored to the Internet Archive at
  [archive.org/details/mushaf-warsh-asbahani](https://archive.org/details/mushaf-warsh-asbahani)
  (`https://archive.org/download/mushaf-warsh-asbahani/asbahani.zip`). This is a backup only — the app
  does not use it. e32 is not mirrored there (its pages are nquran.com's; the archive is public).

| Edition | Latest pack | Contents |
|---|---|---|
| `asbahani` | [`asbahani-v2`](https://github.com/messaoudzahi/mushaf-warsh-data/releases/tag/asbahani-v2) | Warsh `an Nafi`, via al-Asbahani — 604 framed WebP pages |
| `e32` | [`e32-v1`](https://github.com/messaoudzahi/mushaf-warsh-data/releases/tag/e32-v1) | Warsh `an Nafi` (qasr al-badal, fath dhawat al-ya) — 604 pages |

Each zip contains `surahs.json`, `pages.json`, `regions.json`, `sections.json` and `pages/001 … 604` (WebP, or JPEG for older packs).

## Releasing a new pack

The source repo builds the zip and catalog with `make_edition_packs.py`:

```sh
# build the zip and write catalog.json with release-download urls
python3 make_edition_packs.py --only <id> --version <n> --merge \
  --release-base https://github.com/messaoudzahi/mushaf-warsh-data/releases/download

# publish the zip as a release asset
gh release create <id>-v<n> --repo messaoudzahi/mushaf-warsh-data dist/<id>.zip

# then commit the updated catalog.json here on main (zips are NOT committed)
```

Note: the app does **not** yet act on a version bump — `EditionManager` only offers editions that are
not installed, and never compares an installed edition's `version` against the catalog. So a bump reaches
only fresh installs (or a user who removes and re-downloads the edition). An "update available" check is a
pending app feature.

## Copyright

The asbahani mushaf pages were rendered from a printed *مصحف رواية ورش عن نافع من طريق الأصبهاني*; the e32 pages are the property of **[nquran.com](https://www.nquran.com)**. Both are made available here only so the app can download them. The ayah regions (`regions.json`), page sizes and juz/hizb positions were computed from those images; surah names and counts come from the QUL data ([qul.tarteel.ai](https://qul.tarteel.ai)). All rights belong to their respective owners. If you are a rights holder and want something removed or credited differently, please open an issue.
