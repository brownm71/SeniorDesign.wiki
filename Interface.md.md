# Interface — `Interface.py`

`Interface.py` provides the **Spatial Temporal Interface (STI)** class — the recommended high-level API for working with this library. It wraps the lower-level `lib.py` and `fileIO.py` operations behind descriptive, easy-to-use methods.

---

## Class: `STI`

```python
from Interface import STI

sti = STI()
sti.load("game_feed.json")
```

### State

| Attribute | Type | Description |
|---|---|---|
| `parent_object` | `Teams_and_Meta` | The currently loaded dataset |
| `filename` | `str` | Path of the file that was loaded |

---

## Loading & Saving

```python
sti.load("game.json")        # Load from file
sti.save()                   # Overwrite the same file
sti.save("output.json")      # Write to a new path
```

---

## Querying Data

```python
player = sti.get_player("Alice")            # Search all teams
player = sti.get_player("Alice", "Home")    # (teamname arg is noted but not yet filtered)

team   = sti.get_team("Home")               # Returns Team or None
names  = sti.get_team_names()               # Returns list[str]
```

> **Note:** `get_player` currently searches all teams regardless of the `teamname` argument. Name collisions across teams will return the first match.

---

## Combining Data

### `combine_files(filenames_to_combine, method, bayesian)`

Merges one or more external files into the currently loaded STI.

```python
sti.combine_files(
    filenames_to_combine=["feed2.json", "feed3.json"],
    method='A',       # see table below
    bayesian=True
)
```

### `combine_STI(STIs_to_combine, method, bayesian)`

Merges other `STI` objects directly — useful when several feeds have already been loaded separately.

```python
sti2 = STI(); sti2.load("feed2.json")
sti.combine_STI([sti2], method='GI', bayesian=True)
```

### `combine_Teams_and_Meta(Teams_and_Meta_to_combine, method, bayesian)`

Merges raw `Teams_and_Meta` objects — useful when working programmatically without files on disk.

### Method Codes

| Code | Algorithm | Notes |
|---|---|---|
| `'A'` | Arithmetic Mean | Best general-purpose choice |
| `'G'` | Geometric Mean | Pools all points and computes geometric mean in one pass |
| `'GI'` | Geometric Iterative | Pairwise geometric mean; better handles large numbers of inputs |
| `'H'` | Historic | Stacks data without merging; no math applied |

All combine methods validate that `game_ID` matches across all inputs before proceeding.

---

## Full Example

```python
from Interface import STI

# Load primary feed
sti = STI()
sti.load("primary_feed.json")

# Merge two additional feeds using Bayesian arithmetic averaging
sti.combine_files(["feed_2.json", "feed_3.json"], method='A', bayesian=True)

# Query a specific player
alice = sti.get_player("Alice")
positions = alice.get_list_of_positions()
print(positions)

# Save result
sti.save("merged_output.json")
```

---

## `__str__`

```python
print(sti)
# "primary_feed.json : match_2024_finals"
# or "STI: No Parent" if nothing is loaded
```
