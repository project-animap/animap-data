# animap-data

[English](./README.md) | [简体中文](./README.zh-Hans.md)

Animap's public dataset of scene locations from ACG works, released as
occasional snapshots.

Each snapshot contains six per-language JSON files:
`en`, `ja`, `zh-Hans`, `zh-Hant`, `fr`, and `ko`.
All six languages share the same schema; consumers can choose the file for the
language they need and use it directly. Each file is single-language — there
is **no cross-language fallback**, and fields missing for `meta.language`
are simply omitted.

> ⚠️ **Non-commercial use only.** The dataset is published under field-level
> licenses from multiple sources. The full snapshot contains CC BY-NC-SA 4.0
> material, so it is non-commercial only. See
> [License & sources](#license--sources) below.

> 🧪 **Closed beta.** Snapshots during this period are tagged as GitHub
> **pre-releases**. `releases/latest/...` will not point to these versions.
> Use the explicit tag URL below, or pick a version from the
> [Releases page][releases]. Schema and field names may still change without notice.

## Quick start

Replace `<TAG>` (format `YYYY-MM-DD`) with the snapshot version you need.
Pick a version from the [Releases page][releases].

```bash
# Download a specific snapshot (Japanese)
TAG=YYYY-MM-DD
curl -L -o ja.json.gz \
  https://github.com/project-animap/animap-data/releases/download/$TAG/ja.json.gz
gunzip ja.json.gz

# Verify sha256 (optional)
curl -L -O https://github.com/project-animap/animap-data/releases/download/$TAG/SHA256SUMS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

After the dataset reaches GA and is no longer marked as pre-release,
`releases/latest/...` links will start working as well.

Data files are attached to GitHub [releases][releases] and are not committed
to the repository. To inspect the structure without downloading a full
snapshot, see the truncated examples under [`samples/`](./samples/).

## Schema (v1)

Top-level shape:

```jsonc
{
  "meta": {
    /* counts, license, cdn_base_url, etc. */
  },
  "subjects": [
    {
      "bangumi_id": 364450, // stable identifier from bangumi.tv
      "category": "tv",
      "name": "...",
      "aliases": ["...", "..."], // optional, raw alternative titles (not localized)
      "overview": "...", // optional, synopsis in meta.language only (no fallback)
      "origin_country": "JP",
      "original_language": "ja",
      "release_date": "YYYY-MM-DD",
      "poster": {
        // build URL as meta.cdn_base_url + "/" + value
        "original": "subject-poster/<id>/original.jpg",
        "160": "subject-poster/<id>/w160.avif",
        "320": "subject-poster/<id>/w320.avif",
        "480": "subject-poster/<id>/w480.avif",
        "640": "subject-poster/<id>/w640.avif",
      },
      "info": {
        // optional, verbatim Bangumi infobox; keys vary by subject
        "director": "...",
        "animation_studio": "...",
        "broadcast_start": "YYYY-MM-DD",
      },
    },
  ],
  "episodes": [
    /* episode / volume list, composite id "<bangumi>:<type>:[vol<N>:]<number>" */
  ],
  "locations": [
    {
      "id": "Ab3xZ7Qm", // 8-char stable string id
      "bangumi_id": 364450, // subject reference
      "name": "下北沢駅",
      "description": "...",
      "geo": { "lat": 35.66, "lng": 139.66 },
      "country": "日本",
      "region": "東京都",
      "city": "世田谷区",
      "timezone": "Asia/Tokyo",
      "source_name": "<username>@animap", // optional, contributor credit
      "scene_references": [
        {
          "episode_id": "364450:ep:1", // optional, points to episodes[].id
          "timecode": 145, // optional, seconds; mutually exclusive with page
          "page": 12, // optional, page number for book-type subjects
          "image": {
            // build URL as meta.cdn_base_url + "/" + value
            "original": "scene_reference/<uuid>/original.jpg",
            "320": "scene_reference/<uuid>/w320.avif",
            "640": "scene_reference/<uuid>/w640.avif",
            "1280": "scene_reference/<uuid>/w1280.avif",
          },
          "source_name": "<nick>@anitabi", // or "<username>@animap" when user-contributed
          "source_url": "https://...",
        },
      ],
    },
  ],
}
```

Full JSON Schema: [`schema/v1.schema.json`](./schema/v1.schema.json).

### Image URLs

Values under `image` (`scene_references`) and `poster` (`subjects`) are storage
keys relative to `meta.cdn_base_url`. Build a URL as:
`meta.cdn_base_url + "/" + image[size]`.

```
https://cdn.animap.app + / + scene_reference/<uuid>/w640.avif
```

The `original` field is the raw uploaded file (jpg/png). Numeric keys
(`160`, `320`, `480`, `640`, `1280`) are AVIF thumbnails at the corresponding
pixel width — the available sizes vary per image kind. Choose the closest
size for the actual display.

### Stable identifiers

| Entity   | Identifier                                        |
| -------- | ------------------------------------------------- |
| Subject  | `bangumi_id` (subjects without one are excluded)  |
| Location | `id` (8-char stable string)                       |
| Episode  | composite `<bangumi_id>:<type>[:vol<N>]:<number>` |

## License & sources

### License

This dataset is a public snapshot of material from multiple sources.
Different field groups retain their source terms. The full snapshot contains
CC BY-NC-SA 4.0 material and is therefore non-commercial only.

- **Attribution required.** Keep multiple layers of attribution when possible:
  - **Dataset-level.** Credit
    **"Animap contributors (https://animap.app)"** and link to this dataset's
    release page.
  - **Per-item (strongly recommended).** When showing a `scene_reference`
    or a location, also display its `source_name` and link to `source_url`.
- **NonCommercial only.** Commercial use of the full snapshot is not permitted.
- **ShareAlike.** Derivative works must follow the ShareAlike terms of the
  applicable source field groups.

See [`LICENSE`](./LICENSE) for the license notice. The official legal text is
the [Creative Commons legal code][cc-by-nc-sa-legal].

### Data sources

This dataset is derived from several upstream sources. Each source has its own
license terms.

| Field group                                   | Source                                                                                                                          | Terms           |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| `locations.*` (partial), `scene_references.*` | [anitabi.cn](https://anitabi.cn) — see its [API documentation](https://github.com/anitabi/anitabi.cn-document/blob/main/api.md) | CC BY-NC-SA 4.0 |
| `subjects.*` (partial), `episodes.*`          | [Bangumi (bgm.tv)](https://bangumi.tv/)                                                                                         | CC BY-SA        |
| `locations.*`, `scene_references.*` credited `@animap` | Animap contributors ([animap.app](https://animap.app)), named in `source_name`                                        | CC BY-NC-SA 4.0 |
| Multilingual cleanup / translation            | Animap data processing.                                                                                                         | —               |

Multilingual cleanup and translation are part of Animap's data processing
workflow. Some text-processing steps were assisted by **Claude Sonnet 4.6**
(Anthropic). anitabi-derived fields may be typo-corrected, tone-normalized,
and translated; bangumi-derived fields are translated only, with source
content preserved.

Image resources referenced via `meta.cdn_base_url + image[*]` are outside the
scope of this dataset license, and their rights status may vary by resource.
Storage keys are provided only for reference and lookup. Before accessing,
using, or redistributing related resources, confirm that you have the required
permissions.

## Versioning

- `meta.schema_version` (currently `1`) is incremented only for incompatible
  changes. Pre-announcements and parallel-release transition periods are noted
  in [`CHANGELOG.md`](./CHANGELOG.md).
- Snapshots are tagged as `YYYY-MM-DD`. During closed beta, releases are
  produced manually with no fixed cadence.
- During closed beta all snapshots are GitHub **pre-releases**, so
  `releases/latest/...` cannot resolve. Use explicit tag URLs. After GA,
  `latest` will point to the most recent non-prerelease snapshot.

## Issues

- **Missing / wrong locations**: corrections are not available during closed
  beta. This dataset is a one-way dump; edits here will not propagate back to
  the main site.
- **Schema bugs / field requests**: open an [issue][issues].

[cc-by-nc-sa-legal]: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode
[cc-by-nc-sa-legal-zh]: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.zh-hans
[issues]: https://github.com/project-animap/animap-data/issues
[releases]: https://github.com/project-animap/animap-data/releases
