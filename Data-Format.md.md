# Data Format

All data is stored in JSON files. The canonical schema is defined in `FORMAT.json`.

## Top-Level Structure

```json
{
    "metadata": { ... },
    "teams/groups": { ... }
}
```

---

## `metadata`

| Field | Type | Description |
|---|---|---|
| `version` | float | Schema version number |
| `game_ID` | string | Unique identifier for the event. Files can only be merged if their `game_ID` matches. |
| `date` | string | Date the file was created or last written (`MM/DD/YYYY`) |
| `time_step` | string (numeric) | The regular interval between timestamps (e.g. `"1"` for 1 second) |
| `allowable_distance` | float | Legacy / informational field for maximum allowable deviation |
| `net_standard_deviation` | float | RMS of all per-point standard deviations across the dataset. Populated after a `combine()` call. |

---

## `teams/groups`

A dictionary keyed by team name. Each team is a dictionary keyed by player name.

```json
"teams/groups": {
    "TEAM 1": {
        "player_1": {
            "<timestamp>": [
                {
                    "LOCATION": [x, y],
                    "CONFIDENCE": 0.85,
                    "NUMPOINTS": 3,
                    "SD": 1.2
                }
            ]
        }
    }
}
```

### Per-Player Data

Each player maps **timestamp strings** to a **list of observation dictionaries**. Having more than one dictionary at a timestamp means the data is in *historic* (un-merged) form.

### Observation Dictionary Fields

| Field | Type | Description |
|---|---|---|
| `LOCATION` | `[float, float]` | `[x, y]` coordinates |
| `CONFIDENCE` | float `[0, 1]` | Confidence in this measurement |
| `NUMPOINTS` | int | Number of raw observations aggregated into this point |
| `SD` | float | Per-point standard deviation (populated after merging) |

### Historic vs Compressed

- **Historic**: multiple dicts in the list at one timestamp — raw data from several sources stacked together.
- **Compressed**: exactly one dict per timestamp — the result after a merge/averaging operation.

---

## Example

```json
{
    "metadata": {
        "version": 1.0,
        "game_ID": "match_2024_finals",
        "date": "4/24/2026",
        "time_step": "1",
        "allowable_distance": 0.5,
        "net_standard_deviation": 1.73
    },
    "teams/groups": {
        "Home": {
            "Alice": {
                "0.0": [{"LOCATION": [12.4, 33.1], "CONFIDENCE": 0.91, "NUMPOINTS": 5, "SD": 0.8}],
                "1.0": [{"LOCATION": [12.9, 33.6], "CONFIDENCE": 0.88, "NUMPOINTS": 5, "SD": 1.1}]
            }
        }
    }
}
```
