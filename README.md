# mushaf-warsh-data

Data packs for the **مصحف ورش** app ([mushaf-warsh](https://github.com/messaoudzahi/mushaf-warsh), private source repo). The app contains no mushaf pages: on first launch it reads `catalog.json` from this repository and downloads the edition the user picks.

## Files

| File | What |
|---|---|
| `catalog.json` | list of editions the app offers (`id`, `name`, `version`, `size`, `url` relative to the catalog) |
| `asbahani.zip` | Warsh `an Nafi`, via al-Asbahani (604 pages) |
| `e32.zip` | Warsh `an Nafi` (qasr al-badal, fath dhawat al-ya) (604 pages) |

Each zip contains `surahs.json`, `pages.json`, `regions.json`, `sections.json` and `pages/001.jpg … 604.jpg`.

The app reads `https://raw.githubusercontent.com/messaoudzahi/mushaf-warsh-data/main/catalog.json`; the zips must sit next to it on the `main` branch. Each zip must stay under 100 MB (GitHub's file limit). When an edition changes, bump its `version` in `catalog.json`.

## Copyright

The mushaf page images are the property of **[nquran.com](https://www.nquran.com)** and are made available here only so the app can download them. The ayah regions (`regions.json`), page sizes and juz/hizb positions were computed from those images; surah names and counts come from the QUL data ([qul.tarteel.ai](https://qul.tarteel.ai)). All rights belong to their respective owners. If you are a rights holder and want something removed or credited differently, please open an issue.
