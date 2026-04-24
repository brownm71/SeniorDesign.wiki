# Simulating Flawed Data — `flaw.py`

`flaw.py` provides utilities to **synthetically corrupt** a perfect dataset and **evaluate** how well a reconstruction compares to the ground truth. This is the primary tool used for benchmarking and algorithm comparison.

---

## Corruption Functions

### `remove_points(file, chance_to_remove) -> Teams_and_Meta`

Randomly deletes individual data points at each timestamp.

```python
flawed = remove_points(file, chance_to_remove=20.0)  # removes ~20% of points
```

### `vary_points(file, max_amount_to_vary, chance_to_vary, confidence_multiplier) -> Teams_and_Meta`

Randomly perturbs the `LOCATION` of points by a random amount up to `max_amount_to_vary` in each axis. Also scales down the `CONFIDENCE` by `confidence_multiplier`.

```python
flawed = vary_points(file, max_amount_to_vary=15.0, chance_to_vary=75.0, confidence_multiplier=0.5)
```

`confidence_multiplier` can be a `float` or a **callable** (e.g. `lambda: random.uniform(0.2, 0.4)`) for randomised confidence degradation.

### `make_outlires(file, number_of_outlires_per_player, min_dev, max_dev) -> Teams_and_Meta`

Selects random timestamps per player and shifts their position by a large random amount (between `min_dev` and `max_dev`), simulating gross sensor errors.

```python
corrupted = make_outlires(file, number_of_outlires_per_player=3, min_dev=100, max_dev=500)
```

### `create_flawed(file, chance_of_missing_points, max_vary_amount, chance_to_vary, confidence_multiplier) -> Teams_and_Meta`

Convenience wrapper that deep-copies the input and applies `remove_points` and/or `vary_points` based on which arguments are provided (pass `None` to skip a step).

```python
flawed = create_flawed(
    file,
    chance_of_missing_points=10,
    max_vary_amount=15,
    chance_to_vary=75,
    confidence_multiplier=0.66
)
```

---

## Reconstruction Functions

### `create_reconstructed(...) -> Teams_and_Meta`

The main benchmarking function. Creates `number_of_flawed` corrupted copies of the input file and merges them all together using `Teams_and_Meta.combine()`.

```python
reconstructed = create_reconstructed(
    file,
    number_of_flawed=5,
    chance_of_missing_points=10,
    max_vary_amount=15,
    chance_to_vary=75,
    confidence_multiplier=randomThing,  # callable
    bayesian=True
)
```

### `create_reconstructed_geometric(...) -> Teams_and_Meta`

A variant that uses geometric or historic merging for all but the final file, then applies `combine(..., 'Geometric')` for the last merge.

---

## Evaluation Functions

### `evaluate(perfect_file, constructed_file, method) -> (result, missing_times)`

Compares a reconstructed file to the ground truth, point by point.

- For each player at each timestamp, computes `(px - cx) + (py - cy)`.
- Missing timestamps in the constructed file are treated as zero error (the perfect position is substituted).
- `method` is any aggregation function applied to the list of differences (e.g. `sum`, `abs_add`, `true_div`).

```python
error, missing = evaluate(perfect_file, reconstructed, method=true_div)
print(f"Average per-axis error: {error:.4f}")
```

### `abs_add(iterable) -> float`

Sums the absolute values of all elements. Useful as an `evaluate` method.

### `true_div(iterable) -> float`

Computes the mean absolute error, dividing by `len × 2` to account for separate x and y contributions.

---

## Typical Benchmarking Pattern

```python
import random
from flaw import create_reconstructed, evaluate, true_div
from fileIO import readJson

random.seed(42)
file = readJson("ground_truth.json")

for n in range(2, 11):
    random.seed(42)
    reconstructed = create_reconstructed(file, n, 10, 15, 75, 0.5, bayesian=True)
    error, _ = evaluate(file, reconstructed, true_div)
    print(f"N={n}: avg error = {error:.4f}")
```
