# R-Tree: 10-Dimensional Spatial Index

A from-scratch C++ implementation of an **R-tree** — a multidimensional spatial index used for nearest-neighbor and range queries over point data. This one indexes points in **10-dimensional space** and is validated against a brute-force baseline.

## What it does

The program:

1. **Builds an R-tree** by inserting `n = 2000` random 10-D points one at a time, using **quadratic-cost node splitting** (Guttman's R-tree split algorithm) whenever a node exceeds its capacity.
2. Generates `k = 10` random query points.
3. For each query point, runs three algorithms and prints their results so they can be compared directly:
   - **Algorithm output** — nearest neighbor found via R-tree branch-and-bound search (`Nearest_Neighbour`), using `mindist`/`minmaxdist` pruning bounds to avoid visiting the whole tree.
   - **Brute force output** — nearest neighbor found by scanning all `n` points linearly (`Brute`), used as ground truth.
   - **Rectangular Query** — for each query point, a hyper-cube range of half-width `delta = 7` is searched (`search`), and the closest point *within that range* is reported.

Because the algorithm and brute-force sections use the same query points and the same distance metric, their outputs should match exactly — this is effectively a correctness check for the R-tree's nearest-neighbor search baked into the program's own output.

## Key parameters (top of `code.cpp`)

| Macro/variable | Meaning | Value |
|---|---|---|
| `D` | Dimensionality of points | `10` |
| `m` | Minimum entries per node | `3` |
| `M` | Maximum entries per node (split threshold) | `5` |
| `n` (in `main`) | Number of points indexed | `2000` |
| `k` (in `main`) | Number of query points | `10` |
| `t` (in `main`) | Distance metric: `0`=Chebyshev, `1`=Manhattan, `2`=Euclidean | `2` (Euclidean) |
| `delta` (in `main`) | Half-width of the rectangular query box | `7` |

## Core structures & algorithms

- **`node`** — an R-tree node: a bounding box (`L`, `R` arrays of length `D`), a `type` (`0` = leaf data point, `1` = leaf node holding data points, `2`+ = internal node), and a list of `children`.
- **`insert` / `insert_main`** — recursively descends to the leaf whose bounding box needs the least enlargement to hold the new point, inserts it, and propagates a node split back up the tree if a node overflows.
- **`quad_split`** — Guttman's quadratic split: picks the pair of children that would waste the most area if grouped together as the two seeds, then distributes the rest by greedily minimizing bounding-box enlargement (respecting the minimum fill `m`).
- **`Nearest_Neighbour`** — branch-and-bound NN search using `mindist` (minimum possible distance to a node's bounding box) and `minmaxdist` (a tighter upper bound) to prune subtrees that can't contain a closer point than what's already been found.
- **`search`** — range query: recursively visits nodes whose bounding box overlaps the query rectangle, collecting all points that fall inside.
- **`Brute`** — linear scan baseline for nearest-neighbor, used to sanity-check the R-tree's search results.
- **`dist`** — supports Manhattan (`type=1`), Euclidean (`type=2`), and Chebyshev/L∞ (`type=0`) distance.

## Build & run

```bash
g++ -O2 -std=c++17 code.cpp -o rtree_demo
./rtree_demo
```

No input is required — points and queries are generated with `rand()` at runtime, so output will differ between runs (`srand()` is not called, so results are seeded the same way as your platform's default `rand()` state unless you add seeding yourself).

## Sample output

Running the program prints, in order: the 10 random query points, the R-tree algorithm's nearest-neighbor result per query, the brute-force nearest-neighbor result per query (for comparison), and the rectangular-query nearest-neighbor-within-range result per query. See `output.txt` for an example run — note the **Algorithm output** and **Brute force output** sections match exactly, confirming the R-tree search returns the true nearest neighbor.

## Known limitations

- `delete_main` / `Del` (point deletion) are stubbed out and commented out — deletion is not implemented.
- Node capacity (`M = 5`) is fixed at compile time via macros rather than being a runtime/template parameter.
- Points and tree memory are not explicitly freed at program exit (acceptable for a short-lived benchmark program, but not suitable for long-running use as-is).
- Uses raw `new`/pointers throughout rather than RAII/smart pointers.