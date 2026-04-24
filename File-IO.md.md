# File I/O — `fileIO.py`

`fileIO.py` handles all reading and writing of the project's JSON format.

---

## `readJson(filename) -> Teams_and_Meta`

Reads a JSON file from disk and constructs a fully populated `Teams_and_Meta` object.

```python
from fileIO import readJson

data = readJson("path/to/game.json")
# data.teams  -> list[Team]
# data.meta   -> dict
```

**Behaviour:**
- Iterates over every team name key in `"teams/groups"`.
- For each team, iterates over every player name and constructs a `Player` from the nested dict.
- All timestamp keys are cast to `float` during loading.

---

## `writeJson(filepath, fileformat: Teams_and_Meta)`

Serialises a `Teams_and_Meta` object back to disk.

```python
from fileIO import writeJson

writeJson("output.json", data)
```

**Behaviour:**
- Writes `metadata` and `teams/groups` keys at the top level.
- Calls each `Team.toDict()` → each `Player.toDict()` recursively.
- Uses `indent=4` for human-readable output.

---

## `combine_files(filenames, output_filename, fill, method, compress)`

A convenience function for directly merging two files on disk without manually instantiating any objects.

```python
from fileIO import combine_files

combine_files(
    filenames=("feed1.json", "feed2.json"),
    output_filename="merged.json",
    fill=False,
    method="Arithmetic"   # or "Geometric"
)
```

| Parameter | Default | Description |
|---|---|---|
| `filenames` | required | Tuple of exactly two input file paths |
| `output_filename` | required | Path for the merged output file |
| `fill` | `False` | If `True`, runs `basicInterpolateFill` after merging |
| `method` | `"Arithmetic"` | `"Arithmetic"` or `"Geometric"` |
| `compress` | `False` | (Parameter exists but unused in current implementation) |

> **Note:** This function checks that both files share the same `game_ID` and raises an exception if not.

> **Tip:** For more control — including Bayesian confidence updates and more combine methods — use the `STI` interface or call `Teams_and_Meta.combine()` directly.

---

## Updating the Timestamp on Write

Some scripts manually update `meta['date']` before writing:

```python
import time
file1.meta['date'] = f'{time.localtime()[1]}/{time.localtime()[2]}/{time.localtime()[0]}'
writeJson('output.json', file1)
```

This is not done automatically by `writeJson` — callers are responsible for it if needed.
