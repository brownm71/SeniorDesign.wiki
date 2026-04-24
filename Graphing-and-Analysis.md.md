# Graphing & Analysis — `graphing.py`

`graphing.py` contains benchmarking workers and matplotlib visualisation code for understanding how reconstruction quality scales with the number of input feeds.

---

## Helper Functions

### `std_div_check(actual, constructed) -> (dict, int)`

Compares the actual and constructed datasets point by point. A point **fails** if its x or y deviation from the actual value exceeds `net_standard_deviation` stored in the constructed file's metadata.

Returns:
- A dict of `(time, player_name)` → `[actual_point, constructed_point]` for all failing points.
- The total count of points checked.

```python
failures, total = std_div_check(actual_file, reconstructed_file)
pass_rate = 1 - len(failures) / total
print(f"Pass rate: {pass_rate:.1%}")
```

### `calc_avrg_conf(actual) -> float`

Computes the mean `CONFIDENCE` value across all non-empty data points in a dataset.

```python
avg = calc_avrg_conf(reconstructed_file)
```

---

## Multiprocessing Workers

Because reconstruction runs are independent per value of N (number of input feeds), `graphing.py` uses `multiprocessing.Pool` to parallelise across CPU cores.

### `process_iteration(i, file_data, random_thing) -> (index, avg_conf, pass_rate)`

For a given `i`, creates a reconstruction with `i+1` flawed inputs and returns:
- The average confidence of the reconstructed dataset.
- The proportion of points that fall within one standard deviation of the actual.

### `process_iteration_2(i, file_data, random_thing) -> (index, average_deviation)`

A refined variant that computes **Euclidean distance** (rather than axis-by-axis difference) between actual and reconstructed positions. This is a more geometrically meaningful error metric.

```python
abs_diff.append(math.sqrt((y_real - y_calc)**2 + (x_real - x_calc)**2))
```

---

## Running the Benchmark

```python
import multiprocessing as mp
from fileIO import readJson
from graphing import process_iteration_2, randomThing

file = readJson("ground_truth.json")
tasks = [(i, file, randomThing) for i in range(1, 15)]

with mp.Pool(processes=mp.cpu_count()) as pool:
    results = pool.starmap(process_iteration_2, tasks)

# results is a list of (index, avg_deviation) tuples
```

> **Important:** Multiprocessing can return results out of order. Always sort by `index` before plotting.

---

## Plotting

After collecting results, the benchmark produces a plot of **Absolute Euclidean Deviation vs. Number of Input Feeds** using matplotlib:

```
Absolute Deviation of Reconstructed Data from Known Data
│
│ ●
│   ●
│     ●
│       ──────
└─────────────────────────────────────────
  2   4   6   8   10  12  14
      Number of Flawed Input Files
```

The expected trend is that average deviation **decreases** as more feeds are combined, demonstrating the aggregation benefit.

---

## `randomThing()`

A helper used in benchmarks that returns a random confidence multiplier between 0.20 and 0.40 — simulating sources with varying reliability:

```python
def randomThing():
    return random.randint(20, 40) / 100
```
