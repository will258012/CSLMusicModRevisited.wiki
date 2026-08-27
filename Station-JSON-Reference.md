# Station JSON Reference

CSL Music Mod Revisited reads station files with the exact lowercase extension `.json` from the root of each active `CSLMusicMod_Music` directory.

## Schema

<details open>
<summary><strong>name</strong> <code>string</code> &nbsp; <img alt="REQUIRED" src="https://img.shields.io/badge/REQUIRED-d1242f?style=flat-square"></summary>

Sets the station's internal identifier. Give each custom station a unique name.

If you omit `collections`, the loader looks for a collection with the same name.

```json
{
  "name": "string"
}
```

</details>

<details>
<summary><strong>collections</strong> <code>string[]</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Selects the content collections available to the station.

The loader compares collection names by letter case. It treats `night`, `Night`, and `NIGHT` as separate collections. See [Collection name resolution](#collection-name-resolution) for names derived from folders and game content.

```json
{
  "collections": ["string"]
}
```

</details>

<details>
<summary><strong>thumbnail</strong> <code>string</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Names an image relative to the station JSON file. The mod uses its built-in station thumbnail when you omit this field or the loader cannot find the file.

```json
{
  "thumbnail": "string"
}
```

</details>

<details>
<summary><strong>schedule</strong> <code>object[]</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Defines the radio state chain. Each state requires three fields:

| Field | Type | Required | Behavior |
| --- | --- | --- | --- |
| <strong>type</strong> | string | Yes | Content type. Parsing ignores letter case. |
| <strong>min</strong> | integer | Yes | Minimum number of items for the state. |
| <strong>max</strong> | integer | Yes | Maximum number of items for the state. |

Supported type names are `Music`, `Blurb`, `Talk`, `Commercial`, and `Broadcast`.

Use a non-negative `min`, set `max` to at least `min`, and include content for each required type. The loader creates the station without validating those relationships.

```json
{
  "schedule": [
    { "type": "Music", "min": 0, "max": 1 }
  ]
}
```

If you omit `schedule` or leave it empty, the mod generates one from the content types in the selected collections. Generated ranges use 1 to 5 for music, 0 to 3 for commercials, and 0 to 1 for the other content types.

</details>

<details>
<summary><strong>filters</strong> <code>object</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Maps case-sensitive names to reusable context conditions.

Supported condition types are `time`, `weather`, `mood`, and `disaster`. Type names are case-sensitive. See [Context-Sensitive Radio](Context-Sensitive-Radio) for their fields and evaluation rules.

</details>

<details>
<summary><strong>contexts</strong> <code>object[]</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Selects collections and songs through named or inline conditions.

| Field | Type | Required | Behavior |
| --- | --- | --- | --- |
| <strong>conditions</strong> | array of arrays | Yes | Outer entries are OR branches. Terms inside one branch use AND. |
| <strong>collections</strong> | string[] | Yes | Selects collections when the context applies. The loader adds these names to the station's full collection set. |
| <strong>songs</strong> | string[] | No | Restricts the context to exact display names. An absent or empty array selects each song in the context collections. |

```json
{
  "contexts": [
    {
      "conditions": [["filterName"]],
      "collections": ["string"],
      "songs": ["string"]
    }
  ]
}
```

A condition term can reference `filters` by name or contain an inline condition object. The loader logs an unknown filter name and adds no condition to that branch.

The loader checks contexts in array order and uses the first match. With no match, it permits all content assigned to the station.

See [Context-Sensitive Radio](Context-Sensitive-Radio) for their fields and evaluation rules.

</details>

The current loader ignores top-level `description`, context `name`, and unknown metadata. These fields cannot control playback.

The loader rejects the whole station if a required field has the wrong JSON type, a schedule type is unknown, or another parse operation throws an exception.

## Collection name resolution

The loader derives collection names from file locations:

- Local root files use `Userdefined`.
- An immediate child directory uses its directory name.
- A music pack's root files use `MusicPack ` followed by the pack mod's displayed name.
- A music pack's immediate child directory uses its directory name.
- Vanilla radio content uses names such as `Music: <station internal name>` and equivalent prefixes for other content types.

## Examples

The examples below use JSONC-style `//` comments for explanation. Remove the comments before saving a strict JSON file.

<details open>
<summary><strong>Example (from schema)</strong></summary>

```jsonc
{
  "name": "string", // Required station identifier.
  "collections": ["string"], // Optional base collections; defaults to the station name.
  "thumbnail": "string", // Optional image path relative to this JSON file.
  "schedule": [
    { "type": "Music", "min": 0, "max": 1 } // Optional state chain entry.
  ],
  "filters": {
    "filterName": {
      "type": "time", // Supported types: time, weather, mood, or disaster.
      "from": 0,
      "to": 24,
      "not": false
    }
  },
  "contexts": [
    {
      "conditions": [["filterName"]], // Every term in a branch uses AND; branches use OR.
      "collections": ["string"], // Collections used when this context matches.
      "songs": ["string"] // Optional exact display-name filter.
    }
  ]
}
```

</details>

<details>
<summary><strong>Example</strong></summary>

```jsonc
{
  "name": "City Hours", // Also used as the station's internal identifier.
  "collections": ["Day", "Night", "Ident"], // Base collections available to this station.
  "thumbnail": "City Hours.png", // Resolved relative to this JSON file.
  "schedule": [
    { "type": "blurb", "min": 0, "max": 1 }, // Optional station ID before music.
    { "type": "music", "min": 2, "max": 4 } // Play two to four music entries.
  ],
  "filters": {
    "night": { "type": "time", "from": 20, "to": 6 }, // Crosses midnight: 20:00 through 06:00.
    "day": { "type": "time", "from": 6, "to": 20 } // The daytime range.
  },
  "contexts": [
    {
      "conditions": [["night"]], // Contexts are checked from top to bottom.
      "collections": ["Night", "Ident"] // Night music plus station IDs.
    },
    {
      "conditions": [["day"]], // Used when the day filter matches.
      "collections": ["Day", "Ident"] // Day music plus station IDs.
    }
  ]
}
```

</details>

## Next step

Read [Context-Sensitive Radio](Context-Sensitive-Radio) for the full field reference and evaluation rules for `filters` and `contexts` conditions.
