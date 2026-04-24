# Algorithms Deep Dive

This page explains the mathematical foundations behind each algorithm available in the system.

---

## Merge Methods

When combining two datasets, you choose a method that determines how positions and confidences from each source are reconciled.

---

### Arithmetic Mean (`'Arithmetic'` / `'A'`)

**Best for:** General purpose use. Fast and intuitive.

Each merged position is a **confidence-and-NUMPOINTS weighted arithmetic mean**:

```
new_x = (w₁·c₁·x₁ + w₂·c₂·x₂) / (w₁·c₁ + w₂·c₂)
```

Where `w = NUMPOINTS` and `c = CONFIDENCE`.

This gives more weight to positions that came from more observations and were reported with higher confidence.

---

### Geometric Mean (`'Geometric'` / `'G'`)

**Best for:** Situations where outliers should have less influence than in arithmetic averaging.

All points at a timestamp are pooled into lists and the **weighted geometric mean** is computed:

```
weighted_geometric_avg(values, weights) =
    exp( Σ(wᵢ · log(vᵢ_scaled)) / Σ(wᵢ) )   (then descaled)
```

Because geometric mean requires positive inputs, values are linearly scaled to `[1, 10000]`, the mean is computed in log-space, and the result is descaled back.

> The geometric mean is less sensitive to extreme values than the arithmetic mean, making it more robust when some sources have large errors.

---

### Geometric Iterative Mean (`'GeometricIt'` / `'GI'`)

**Best for:** Incrementally adding feeds one at a time while maintaining a running estimate.

Rather than pooling all points at once, this computes the geometric mean **pairwise and iteratively**:

```
result = geometric_mean(point₁, point₂)
result = geometric_mean(result,  point₃)
...
```

Confidence is updated at each step using either the standard or Bayesian update rule.

---

### Historic (`'H'`)

**Best for:** Preserving all raw data before committing to a merge strategy.

No math is applied. All data points from the incoming file are **appended** to the corresponding timestamp lists. The dataset remains in *historic form* (multiple dicts per timestamp) and must be compressed later if a single-point representation is needed.

---

## Confidence Update Rules

After merging two points, the confidence of the result must be recalculated.

### Standard Update (`update_confidence`)

The behaviour depends on whether the two observations **agree** (similarity ≥ 0.45) or **disagree**:

**Agreement:**
```
new_conf = max(c₁, c₂) + (1/total_points) · (1 - max(c₁, c₂)) · min(c₁, c₂)
```
Confidence is pulled toward 1, with the smaller confidence acting as a "boost" scaled by how many total points have been incorporated.

**Disagreement:**
```
new_conf = ((c₁ + c₂) / 2) · (1/total_points) · (similarity / 0.45)
```
Confidence is reduced — the more the points disagree and the more total observations there are, the lower the confidence falls.

---

### Bayesian Update (`update_confidence_bayesian`)

Models the observation as evidence for or against the true position.

```
P(True | Obs) = P(Obs | True) · P(True) / P(Obs)
```

- If the two sources agree (`similarity ≥ 0.45`): the likelihood of the observation given the hypothesis is `currConf`.
- If they disagree: the likelihood is `1 - currConf`.

This produces a principled posterior confidence that accounts for both the strength of evidence and the prior reliability of each source.

---

## Similarity Score

Both update rules use a **similarity score** between two points to determine if they agree.

```
similarity = dot(p₁, p₂) / max(|p₁|, |p₂|)²
similarity = (similarity + 1) / 2   →  maps to [0, 1]
```

This is a modified cosine similarity that penalises both angular difference and magnitude difference. A similarity of `1.0` means identical points; below `0.45` is treated as disagreement.

---

## Interpolation

### Linear (Basic) Interpolation

For a missing point at index `i` with known neighbours at indices `L` (left) and `R` (right):

```
t = (i - L) / (R - L)
interpolated = left_point + t · (right_point - left_point)
```

Applied independently to x and y. Generalised to N dimensions.

### Catmull-Rom Spline Interpolation

Uses four control points (two on each side of the gap) for a smoother curve:

```
f(t) = 0.5 · [
    2·P₁
  + (-P₀ + P₂)·t
  + (2P₀ - 5P₁ + 4P₂ - P₃)·t²
  + (-P₀ + 3P₁ - 3P₂ + P₃)·t³
]
```

Where `t ∈ [0, 1]` is the normalised position within the gap. This produces C1-continuous curves (matching tangents at knots), which better approximates natural motion.

For edge cases (missing a second neighbour on one side), a phantom point is synthesised by extrapolating from the available neighbours.

---

## Standard Deviation Computation

After merging, each point gets a per-point SD computed from the spread of the raw contributing points:

```
SD = max(SD_x, SD_y)
```

Taking the maximum rather than averaging gives a circular rather than elliptical uncertainty region — a conservative choice.

The **dataset-level SD** stored in metadata is the arithmetic mean of all per-point SDs across all players and times.
