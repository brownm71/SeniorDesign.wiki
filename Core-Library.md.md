# Core Library — `lib.py`

`lib.py` contains all data structures and mathematical operations. Everything else in the project builds on top of these classes.

---

## Class: `Player`

Represents a single tracked entity across all time steps.

### Key Attribute

```python
times_to_pos: dict[float, list[dict[str, tuple | float]]]
```

Maps float timestamps to a list of observation dictionaries. See [Data Format](Data-Format.md) for the shape of each dict.

### Methods

#### Interpolation

| Method | Description |
|---|---|
| `basicInterpolateFill(timestep)` | Fills missing timestamps using **linear interpolation** between the nearest known neighbours on each side. Marks filled points with `CONFIDENCE = 0.01`. |
| `splineInterpolateFill(timestep, doBasicInterpolatePass)` | Fills gaps using **Catmull-Rom spline interpolation**, which produces smoother curves by considering two points on each side. Falls back to `basicInterpolateFill` for edge cases if `doBasicInterpolatePass=True`. |

#### Compression (Multi-point → Single-point)

| Method | Description |
|---|---|
| `compress(round_place, bayesian)` | Collapses multiple observations at the same timestamp into one using a **weighted arithmetic mean** (weighted by `NUMPOINTS × CONFIDENCE`). Confidence is updated via `update_confidence` or `update_confidence_bayesian`. |
| `compress_geometric(round_place)` | Same collapse but uses a **weighted geometric mean** for the positions. |
| `compress_geometric_iterative(round_place, bayesian)` | Iterative pairwise geometric mean — computes the geometric mean of the first two points, then uses that result with the third point, and so on. |

#### Cross-Player Combination

These methods combine `self` with `other` (a second `Player` object for the same player from a different source file).

| Method | Description |
|---|---|
| `combine_arithmetic(other, bayesian)` | Weighted arithmetic mean of positions. Compresses either player first if they have multiple points at a timestamp. |
| `combine_geometric(other)` | Weighted geometric mean — pools all points from both players at each timestamp and computes the geometric mean. |
| `combine_geometric_iterative(other, bayesian)` | Pairwise iterative geometric mean across two players. |

#### Analysis Helpers

| Method | Description |
|---|---|
| `calc_velocity_estimate()` | Estimates instantaneous velocity at each timestamp using central differences (or forward/backward at the edges). Stored in `times_to_velocitys`. |
| `get_estimated_velocity(time)` | Returns the velocity at a given time (calls `calc_velocity_estimate` if not yet done). |
| `get_list_of_positions()` | Compresses the player and returns an ordered list of `[x, y]` positions. |
| `get_times_from_location(location, allowable_radius)` | Returns all timestamps where the player was within `allowable_radius` of `location`. |

---

## Class: `Team`

A named container for a list of `Player` objects.

```python
class Team:
    name: str
    list_of_players: list[Player]
```

### Methods

| Method | Description |
|---|---|
| `add(player)` | Appends a `Player` to the team. |
| `toDict()` | Serialises the team to a plain dict (used by `fileIO.writeJson`). |

---

## Class: `Teams_and_Meta`

The top-level object returned by `fileIO.readJson`. Holds all teams and the metadata dict.

```python
class Teams_and_Meta:
    teams: list[Team]
    meta: dict
```

### Methods

#### Copying

| Method | Description |
|---|---|
| `copy()` | Deep-copies all teams and shallow-copies metadata. Use this before destructive operations. |

#### Combining

| Method | Signature | Description |
|---|---|---|
| `combine(other, method, fill, bayesian)` | `method ∈ {'Arithmetic', 'Geometric', 'GeometricIt'}` | Merges `other` into `self` using the chosen algorithm, then optionally interpolates gaps and computes standard deviation. This is the **primary merge entry point**. |
| `combine_historic(other)` | — | Stacks all data points from `other` into `self` without doing any math. Useful as a preprocessing step or for keeping raw data. |

#### Compression & Interpolation

| Method | Description |
|---|---|
| `compress(nplaces)` | Compresses every player in every team. |
| `interpolate()` | Runs `basicInterpolateFill` on every player. |

#### Standard Deviation

| Method | Description |
|---|---|
| `fill_std_dev(past_self)` | Given a historic copy (`past_self`) and the already-combined `self`, computes per-point SD by measuring the spread of contributing raw points around the merged mean. |
| `calc_dataset_std_dev()` | Computes the RMS of all per-point SDs and writes it to `meta['net_standard_deviation']`. |

---

## Module-Level Functions

### Averaging

```python
weighted_geometric_avrg(values, weights, top_range=10000) -> float
```

Computes the weighted geometric mean of a list of values. Because geometric mean requires positive inputs, values are first **scaled to the range `[1, top_range]`**, the weighted log-mean is computed, then the result is descaled back to the original range.

### Similarity

```python
similarity_calc(m1, m2) -> float  # returns [0, 1]
```

Treats the two points as vectors from the origin and computes a modified cosine similarity, penalising both angle difference and magnitude difference. The raw result in `[-1, 1]` is mapped to `[0, 1]`. A score above `0.45` is treated as "agreeing" observations.

### Confidence Updates

```python
update_confidence(c1, c2, similarity, total_points) -> float
```

- If `similarity ≥ 0.45` (observations agree): scales toward 1 starting from `max(c1, c2)`, boosted by the smaller confidence and penalised by `1/total_points`.
- If `similarity < 0.45` (observations disagree): averages the confidences and scales down proportionally to how different the points are.

```python
update_confidence_bayesian(newConf, currConf, similarity) -> float
```

Applies Bayes' theorem. The likelihood of the observation being "true" is set to `currConf` if observations agree (`similarity ≥ 0.45`) or `1 - currConf` if they disagree. The posterior is:

```
P(True | Obs) = P(Obs | True) × P(True) / P(Obs)
```

### Statistics

```python
calc_standard_dev(points, mean, num_pts) -> float
net_standard_deviation(sds, num_sd) -> float   # arithmetic mean of SDs
```

### Interpolation Math

```python
catmull_formula(p0, p1, p2, p3, t) -> float
```

The Catmull-Rom spline formula used by `splineInterpolateFill`. Takes four control points and a normalised parameter `t ∈ [0, 1]`.
