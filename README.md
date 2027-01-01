
# blood-dsa

Verified, property-tested data structures and algorithms library for the [Blood](https://blood-lang.org) programming language.

## Features
- **Formally Verified & Property-Tested:** Built using Blood's refinement types and property-based testing to prevent out-of-bounds and edge-case bugs.
- **Zero External Dependencies:** Pure Blood implementation designed for fast compilation and AI-agent legibility.

## Modules
- [x] **Searching:** Binary Search, Lower Bound, Upper Bound (`src/search.blood`)
- [x] **Sorting:** Single-Buffer Merge Sort, 3-Way Quick Sort (`src/sorting.blood`)
- [x] **Range Queries:** 1D Prefix Sums, Difference Array (`src/range.blood`)
- [x] **Disjoint Sets:** Bounds-Safe Union-Find (`src/dsu.blood`)
- [x] **Heaps & Trees:** Binary Min-Heap (`src/heap.blood`), Fenwick Tree (`src/fenwick.blood`), Segment Tree (`src/segtree.blood`)
- [x] **Graphs:** Weighted Adjacency List & Dijkstra (`src/graph.blood`)


## License
MIT
