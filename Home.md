
# Spatial-Temporal Tracking & Aggregation

Welcome to the wiki for the **Spatial-Temporal Tracking & Aggregation** project. This system ingests position-tracking data from multiple sources (e.g., multiple sensors or cameras covering the same game), merges them into a single high-confidence dataset, and exposes the result through a clean interface.

---

## Table of Contents

1. [Project Overview](Project-Overview.md)
2. [Data Format](Data-Format.md)
3. [Core Library — `lib.py`](Core-Library.md)
4. [File I/O — `fileIO.py`](File-IO.md)
5. [Interface — `Interface.py`](Interface.md)
6. [Simulating Flawed Data — `flaw.py`](Flaw-and-Evaluation.md)
7. [Graphing & Analysis — `graphing.py`](Graphing-and-Analysis.md)
8. [Algorithms Deep Dive](Algorithms.md)
9. [Image Recognition and Localization](https://github.com/brownm71/SeniorDesign/wiki/Image-Recognition-and-Localization-Front%E2%80%90End)
9. [Quickstart](Quickstart.md)

---

## At a Glance

| Module | Purpose |
|---|---|
| `lib.py` | Core data structures (`Player`, `Team`, `Teams_and_Meta`) and all aggregation math |
| `fileIO.py` | Read/write JSON files; `combine_files` utility |
| `Interface.py` | High-level `STI` class — the recommended user-facing API |
| `flaw.py` | Synthetic data corruption & quality evaluation helpers |
| `graphing.py` | Multiprocessing-based benchmarking and matplotlib visualisation |
| `similarities.py` | Experimental alternative similarity metrics |
| `FORMAT.json` | Canonical JSON schema reference |
