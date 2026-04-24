# Project Overview

## What Is This?

This project is a **Spatial-Temporal data aggregation pipeline** for tracking objects (players) across time, where multiple independent data sources each provide noisy or incomplete observations of the same underlying reality.

The core problem it solves: given *N* sensor feeds that each report player positions with varying confidence and coverage, produce a single, unified position dataset that is more accurate than any individual feed.

## Motivating Use Case

Consider a sports game tracked by several camera systems or RFID readers simultaneously. Each system:

- May miss a player for some timestamps (dropout/occlusion)
- May report slightly wrong coordinates (sensor noise)
- Assigns a confidence score to each reading

This library fuses all those feeds into one dataset, propagates confidence mathematically, and fills gaps using interpolation.

## Key Concepts

### Confidence Score
Every position measurement carries a `CONFIDENCE` value between 0 and 1. Higher values mean the source trusted that reading more. All averaging and merging operations are **confidence-weighted**, so high-confidence readings pull the result more strongly.

### NUMPOINTS
Every stored data point also tracks `NUMPOINTS` — how many raw observations were merged to create it. This acts as a second weighting dimension alongside confidence if Bayesian confidence updating is not used.

### Standard Deviation (SD)
After any merge operation, per-point standard deviation is computed from the spread of contributing raw points. A net dataset-level SD is also stored in the metadata. This gives consumers a reliable uncertainty envelope around every position.

### Timestamps
All timestamps are stored as `float` keys. The metadata field `time_step` defines the regular interval between samples.

## Pipeline Summary

```
Raw JSON File(s)
      │
      ▼
  readJson()          ← fileIO.py
      │
      ▼
Teams_and_Meta        ← lib.py data structures
      │
      ├── combine()   ← merge N files using chosen algorithm
      ├── fill()      ← interpolate missing timestamps
      └── fill_std_dev() ← compute uncertainty
      │
      ▼
  writeJson()         ← fileIO.py
      │
      ▼
  Output JSON
```

## Repository Structure

```
project/
├── lib.py                  # Core logic (start here)
├── fileIO.py               # JSON serialisation
├── Interface.py            # High-level STI API
├── flaw.py                 # Data corruption & evaluation utilities
├── graphing.py             # Benchmarking & plotting
├── similarities.py         # Experimental similarity metrics
├── FORMAT.json             # JSON schema reference
├── CombineTest.py          # Manual combine smoke-test
├── stdDivTest.py           # Standard deviation test script
└── testing_Interpolate.py  # Interpolation test script
```
