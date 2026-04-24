# Quickstart

This page gets you up and running as fast as possible.

---

## Prerequisites

- Python 3.10+
- `matplotlib` (only required for `graphing.py`)

```bash
pip install matplotlib
```

No other third-party dependencies are required. All core logic uses the Python standard library.

---

## 1. Prepare Your Data

Create a JSON file matching the [Data Format](Data-Format.md) schema. Use `FORMAT.json` as a template.

At minimum you need:
- A unique `game_ID` in metadata (must match across all files you want to merge).
- A `time_step` value.
- At least one team with at least one player, each with timestamped position observations.

---

## 2. Load and Merge Files

### Using the STI Interface (Recommended)

```python
from Interface import STI

# Load your primary data feed
sti = STI()
sti.load("feed_1.json")

# Merge additional feeds (must share the same game_ID)
sti.combine_files(
    filenames_to_combine=["feed_2.json", "feed_3.json"],
    method='A',        # 'A'=Arithmetic, 'G'=Geometric, 'GI'=GeometricIterative, 'H'=Historic
    bayesian=True
)

# Save the result
sti.save("merged.json")
```

### Using the Low-Level API

```python
from fileIO import readJson, writeJson

f1 = readJson("feed_1.json")
f2 = readJson("feed_2.json")

f1.combine(f2, method='Arithmetic', fill=True, bayesian=True)

writeJson("merged.json", f1)
```

---

## 3. Query the Result

```python
from Interface import STI

sti = STI()
sti.load("merged.json")

# Get a player
alice = sti.get_player("Alice")

# Ordered list of (x, y) positions
positions = alice.get_list_of_positions()

# Estimated velocity at time 5.0
alice.calc_velocity_estimate()
vx, vy = alice.get_estimated_velocity(5.0)

# List all team names
print(sti.get_team_names())
```

---

## 4. Understanding the Output

After `combine()` runs, each data point in the output file includes:

| Field | What it tells you |
|---|---|
| `LOCATION` | Best estimated `[x, y]` position |
| `CONFIDENCE` | How much the system trusts this position (0–1) |
| `NUMPOINTS` | How many raw observations fed into it |
| `SD` | Standard deviation — the uncertainty radius around this position |

The metadata field `net_standard_deviation` gives you a single number summarising uncertainty for the whole dataset.

---

## 5. Benchmark Your Setup

To see how accuracy improves as you add more feeds:

```python
import random
from flaw import create_reconstructed, evaluate, true_div
from fileIO import readJson

file = readJson("ground_truth.json")

for n in [2, 5, 10]:
    random.seed(42)
    r = create_reconstructed(file, n, chance_of_missing_points=10,
                             max_vary_amount=15, chance_to_vary=75,
                             confidence_multiplier=0.5, bayesian=True)
    err, _ = evaluate(file, r, true_div)
    print(f"N={n} feeds → avg per-axis error: {err:.4f}")
```

---

## Choosing a Merge Method

| Scenario | Recommended Method |
|---|---|
| General use, unknown feed quality | `'A'` (Arithmetic) with `bayesian=True` |
| Suspected gross outliers in some feeds | `'GI'` (Geometric Iterative) |
| You want to keep all raw data first | `'H'` (Historic), then compress later |
| Experimental / research comparison | Try all and compare with `evaluate()` |
