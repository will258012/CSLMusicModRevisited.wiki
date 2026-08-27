# Context-Sensitive Radio

Context rules select station content by game time, weather, city happiness, or active disasters. Turn on **Context-sensitive content** under the mod's **Content** settings.

## Schema


<details open>
<summary><strong>filters</strong> <code>object</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Use `filters` when several contexts share a condition. Each key defines a case-sensitive name that a `conditions` branch can reference.

```json
{
  "filters": {
    "filterName": { "type": "time", "from": 0, "to": 24 }
  },
  "contexts": [
    {
      "conditions": [["filterName"]],
      "collections": ["string"]
    }
  ]
}
```

You can place a condition object inside a branch instead of naming it:

```json
{
  "conditions": [
    [
      { "type": "time", "from": 0, "to": 24 }
    ]
  ]
}
```

</details>


<details open>
<summary><strong>contexts</strong> <code>object[]</code></summary>

Selects collections and songs through named or inline conditions.

<details>
<summary><strong>conditions</strong> <code>array[]</code> &nbsp; <img alt="REQUIRED" src="https://img.shields.io/badge/REQUIRED-d1242f?style=flat-square"></summary>

`conditions` uses disjunctive normal form. The outer array contains OR branches; every term inside one branch must match.

```json
{
  "conditions": [
    ["filterName1", "filterName2"],
    ["filterName3"]
  ]
}
```

This example means:

```text
(filterName1 AND filterName2) OR filterName3
```

The loader checks contexts in array order and returns songs from the first match. Put narrow rules before broad rules. With no match, the station can use all assigned content.

</details>

<details>
<summary><strong>not</strong> <code>boolean</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Add `not` to any condition object and set it to `true` to invert that condition's result.

```json
{ "type": "time", "from": 0, "to": 24, "not": true }
```

</details>

<details>
<summary><strong>songs</strong> <code>string[]</code> &nbsp; <img alt="OPTIONAL" src="https://img.shields.io/badge/OPTIONAL-0969da?style=flat-square"></summary>

Restricts a context to exact display names. A display name omits `.ogg` and any recognized content-type suffix from the filename.

```json
{
  "conditions": [["filterName"]],
  "collections": ["string"],
  "songs": ["string"]
}
```

Omit `songs` or leave it empty to include each song in the selected collections.

</details>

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

</details>
</details>

## Condition types

<details>
<summary><strong>time</strong> <code>condition object</code></summary>

| Field | Type | Required | Behavior |
| --- | --- | --- | --- |
| <strong>type</strong> | string | Yes | Must be `time`. |
| <strong>from</strong> | integer | Yes | Start hour from 0 through 24. |
| <strong>to</strong> | integer | Yes | End hour from 0 through 24. |
| <strong>not</strong> | boolean | No | Inverts the condition result when `true`. |

The loader includes both endpoints. A `from` value greater than `to` crosses midnight, so 20 to 6 covers the night. Equal values cover the full day in the current loader.

```json
{ "type": "time", "from": 0, "to": 24, "not": false }
```

</details>

<details>
<summary><strong>weather</strong> <code>condition object</code></summary>

| Field | Type | Required | JSON scale | Loader comparison |
| --- | --- | --- | --- | --- |
| <strong>type</strong> | string | Yes | `weather` | Selects this condition type. |
| <strong>temperature</strong> | integer[2] | No | -100 to 100 | No scaling. |
| <strong>rain</strong> | integer[2] | No | 0 to 10 | Divides each value by 10. |
| <strong>cloudy</strong> | integer[2] | No | 0 to 10 | Divides each value by 10. |
| <strong>foggy</strong> | integer[2] | No | 0 to 10 | Divides each value by 10. |
| <strong>rainbow</strong> | integer[2] | No | 0 to 10 | Divides each value by 10. |
| <strong>northernlights</strong> | integer[2] | No | 0 to 10 | Divides each value by 10. |
| <strong>not</strong> | boolean | No | `true` or `false` | Inverts the condition result when `true`. |

The loader gives omitted weather fields their full default ranges. Each specified range must match.

```json
{
  "type": "weather",
  "temperature": [-100, 100],
  "rain": [0, 10],
  "cloudy": [0, 10],
  "foggy": [0, 10],
  "rainbow": [0, 10],
  "northernlights": [0, 10],
  "not": false
}
```

</details>

<details>
<summary><strong>mood</strong> <code>condition object</code></summary>

| Field | Type | Required | Behavior |
| --- | --- | --- | --- |
| <strong>type</strong> | string | Yes | Must be `mood`. |
| <strong>from</strong> | integer | Yes | Minimum city happiness percentage. |
| <strong>to</strong> | integer | Yes | Maximum city happiness percentage. |
| <strong>not</strong> | boolean | No | Inverts the condition result when `true`. |

The loader includes both endpoints when it compares the range with the city's final happiness value.

```json
{ "type": "mood", "from": 0, "to": 100, "not": false }
```

</details>

<details>
<summary><strong>disaster</strong> <code>condition object</code></summary>

| Field | Type | Required | Behavior |
| --- | --- | --- | --- |
| <strong>type</strong> | string | Yes | Must be `disaster`. |
| <strong>from</strong> | integer | Yes | Minimum active-disaster count. |
| <strong>to</strong> | integer | Yes | Maximum active-disaster count. |
| <strong>of</strong> | string[] | No | Restricts the count to exact internal disaster prefab names. |
| <strong>not</strong> | boolean | No | Inverts the condition result when `true`. |

The loader includes both count endpoints. If you omit `of` or leave it empty, the loader counts each active disaster.

Enable **Detailed logging**, load a city, and search the game log for `[DisasterContext] Disaster names` to find names available in your installed game and DLC set.

```json
{
  "type": "disaster",
  "from": 0,
  "to": 256,
  "of": ["string"],
  "not": false
}
```

</details>

## Examples

The examples below use JSONC-style `//` comments for explanation. Remove the comments before saving a strict JSON file.

<details open>
<summary><strong>Example (from schema)</strong></summary>

```jsonc
{
  "name": "string", // Required station identifier.
  "collections": ["string"], // Optional base collections.
  "filters": {
    "timeFilter": {
      "type": "time", // Time range includes both endpoints.
      "from": 0,
      "to": 24,
      "not": false
    },
    "weatherFilter": {
      "type": "weather", // Omitted weather ranges use their full defaults.
      "temperature": [-100, 100],
      "rain": [0, 10],
      "cloudy": [0, 10],
      "foggy": [0, 10],
      "rainbow": [0, 10],
      "northernlights": [0, 10],
      "not": false
    },
    "moodFilter": {
      "type": "mood", // Compare the city's final happiness percentage.
      "from": 0,
      "to": 100,
      "not": false
    },
    "disasterFilter": {
      "type": "disaster", // Count active disasters; add "of" to filter by prefab name.
      "from": 0,
      "to": 256,
      "of": ["string"],
      "not": false
    }
  },
  "contexts": [
    {
      "conditions": [["timeFilter", "weatherFilter"], ["disasterFilter"]], // (time AND weather) OR disaster.
      "collections": ["string"], // Collections enabled by this context.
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
  "name": "Responsive Radio", // Station identifier.
  "collections": ["Day", "Night", "Emergency"], // All collections the contexts may use.
  "filters": {
    "night": { "type": "time", "from": 20, "to": 6 }, // Night crosses midnight.
    "unhappy": { "type": "mood", "from": 0, "to": 35 }, // Happiness from 0% through 35%.
    "disaster": { "type": "disaster", "from": 1, "to": 256 } // At least one active disaster.
  },
  "contexts": [
    {
      "conditions": [["disaster"]], // Highest priority: emergency content.
      "collections": ["Emergency"]
    },
    {
      "conditions": [["night", "unhappy"]], // Nighttime and low happiness.
      "collections": ["Night"]
    },
    {
      "conditions": [["night"]], // Other nighttime situations.
      "collections": ["Night"]
    }
  ]
}
```

The loader chooses the disaster context first. Daytime without a disaster matches no context, which permits content from `Day`, `Night`, and `Emergency`. Add a broad daytime context at the end to block that fallback.

</details>
