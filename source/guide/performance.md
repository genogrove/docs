# Performance Optimization

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

### Tips for Optimal Performance

#### Choose Appropriate Tree Order

The tree order parameter significantly affects performance:

- **Small datasets** (< 10K intervals): order = 50-100
- **Medium datasets** (10K-1M intervals): order = 100-500
- **Large datasets** (> 1M intervals): order = 500-1000

Higher order values provide:

- Better cache locality (fewer cache misses)
- Reduced tree height (fewer levels to traverse)
- More keys per node (better for sequential access)

```cpp
// For a large genomic dataset
gst::grove<gdt::interval, std::string> my_grove(500);
```

#### Use Sorted Insertion for Pre-sorted Data

When data is already sorted (common for BED/GFF files), use sorted insertion:

```cpp
// For sorted data (e.g., BED files)
grove.insert_data(index, interval, data, gst::sorted);  // Much faster!

// For unsorted data — no tag, full tree traversal (O(log n))
grove.insert_data(index, interval, data);
```

A sorted insert skips the search down the tree, so it is faster than an unsorted insert by a constant
factor. The cost still grows slowly with the height of the tree, because the nodes above the new key
are updated.

#### Use Bulk Insertion for Large Datasets

For loading large datasets (>10K intervals), bulk insertion provides dramatic performance improvements:

```cpp
std::vector<std::pair<gdt::interval, std::string>> data = load_data();

// Bulk insertion - ~10-20x faster than incremental
// The sorted tag skips the sort, so the data must already be sorted
grove.insert_data("chr1", data, gst::sorted, gst::bulk);

// Unsorted data: the bulk tag alone sorts the data first, then inserts it
grove.insert_data("chr1", data, gst::bulk);
```

**Runtime Characteristics:**

- **Empty index**: O(n) bottom-up tree construction

  - Spreads the keys evenly across the leaf nodes (at most order-1 keys per node), so the leaves
    of a batch much larger than one leaf are almost full
  - Then constructs internal layers
  - \~10-20x faster than incremental insertion

- **Existing data**: Appends to rightmost node

  - **CRITICAL**: All new keys must be strictly greater than existing keys
  - This is not checked. A batch that breaks the rule throws nothing and silently corrupts the tree order

**Performance Comparison (1M intervals, empty index):**

| Method                 | Time          | Leaf fill                                   |
| ---------------------- | ------------- | ------------------------------------------- |
| Incremental (unsorted) | 10-20 seconds | Partly full (a full leaf splits in half)    |
| Sorted insertion       | 2-5 seconds   | Almost full (a full leaf stays full)        |
| Bulk insertion         | 0.5-1 second  | Almost full (keys spread evenly)            |

Sorted and bulk insertion both leave the leaves almost full, so the two give a tree of about the
same size. Unsorted insertion splits a full leaf into two halves, so its leaves are partly full
and the tree is larger.

**When to Use Bulk Insertion:**

- Initial loading of large genomic files (BED, GFF, GTF)
- Datasets with >10K intervals per chromosome
- When maximum performance is required
- Building indices for production use
- **Important**: `gst::sorted, gst::bulk` needs sorted input; `gst::bulk` alone sorts the data for you

#### Organize by Chromosome

Always use chromosome/contig names as the index parameter:

```cpp
// Good - organized by chromosome
grove.insert_data("chr1", interval, data);
grove.insert_data("chr2", interval, data);

// Bad - all data in one tree
grove.insert_data("all", interval, data);
```

Benefits:

- Efficient chromosome-specific queries
- Reduced tree traversal for most genomic queries
- Better memory locality for same-chromosome data

### Compression Support

#### Use BGZF

The readers read plain and gzip/BGZF files only (ZSTD, LZ4, BZIP2 and XZ are recognized by
`filetype_detector` but not decompressed — see {doc}`io/index`). Between the two gzip flavours, prefer
**BGZF** (`bgzip`): it is the genomics standard, the readers handle it transparently, and only
BGZF supports the random-access seeks that tabix `region` queries need. Plain gzip is read
sequentially.

```cpp
gio::bed_reader reader1("data.bed.gz");    // BGZF or plain gzip — both handled
gio::bed_reader reader2("data.bed");       // Uncompressed
```

### Memory Management

#### Efficient Memory Usage

The grove uses a deque for key storage, providing:

- Stable pointers (required for graph overlay)
- Better cache locality than individual allocations
- Automatic memory management

```cpp
// Keys are automatically managed
auto* key = grove.insert_data("chr1", interval, data);
// Pointer remains valid until you call compact() or the grove is destroyed
```

#### Graph Overlay Considerations

When using graph overlays, consider:

- Edges are stored separately from the tree structure
- Each edge stores a pointer to its source key, a pointer to its target key and the edge metadata
  (if any), and is listed under both keys
- Memory usage: O(E) where E is number of edges

```cpp
// Clear graph if no longer needed
grove.clear_graph();  // Frees edge memory, keeps keys
```

### Serialization

Save and load grove structures for faster startup:

```cpp
#include <fstream>

// Save grove to disk
{
    std::ofstream out("grove_data.gg", std::ios::binary);
    my_grove.serialize(out);
}

// Load grove from disk
{
    std::ifstream in("grove_data.gg", std::ios::binary);
    auto loaded_grove = gst::grove<gdt::interval, std::string>::deserialize(in);
}
```

**Note:** Serialization saves:

- Tree structure
- All keys and data
- Order parameter
- External (graph-only) keys
- Graph overlay edges (with metadata when `edge_data_type` is non-void)

**Not saved:**

- Rightmost node cache (recalculated on load)

### Query Optimization

#### Chromosome-Specific Queries

Always specify the chromosome when possible:

```cpp
// Fast - searches only chr1 tree
auto results = grove.intersect(query, "chr1");

// Slower - searches all chromosomes
auto all_results = grove.intersect(query);
```

#### Result Processing

Process query results efficiently:

```cpp
auto results = grove.intersect(query, "chr1");

// Get keys once
const auto& keys = results.get_keys();

// Process without repeated calls
for (auto* key : keys) {
    process(key);
}
```

### Benchmarking

Example benchmark for insertion:

```cpp
#include <genogrove/structure/grove/grove.hpp>
#include <genogrove/data_type/interval.hpp>
#include <chrono>
#include <iostream>
#include <string>

namespace gdt = genogrove::data_type;
namespace gst = genogrove::structure;

void benchmark_insertion() {
    gst::grove<gdt::interval, std::string> grove(100);

    const size_t N = 1000000;  // size_t: an int value does not convert to size_t inside {...}
    auto start = std::chrono::high_resolution_clock::now();

    for (size_t i = 0; i < N; ++i) {
        grove.insert_data(
            "chr1",
            gdt::interval{i * 100, i * 100 + 50},
            "feature" + std::to_string(i),
            gst::sorted  // Data is sorted
        );
    }

    auto end = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
        end - start
    );

    std::cout << "Inserted " << N << " intervals in "
              << duration.count() << " ms\n";
    std::cout << "Rate: " << (N / (duration.count() / 1000.0))
              << " insertions/second\n";
}

int main() {
    benchmark_insertion();
    return 0;
}
```

### Best Practices Summary

1. **Choose appropriate tree order** based on dataset size
2. **Use bulk insertion** for large datasets (>10K intervals)
3. **Use sorted insertion** for pre-sorted incremental data
4. **Organize by chromosome** for efficient queries
5. **Use BGZF compression** for genomic files
6. **Specify chromosome** in queries when possible
7. **Clear graph** when edges are no longer needed
8. **Serialize** large groves for faster loading
9. **Benchmark** your specific use case

::::

::::{tab-item} {{ py_tab }}
:sync: py

### Bulk and Fast-Path Inserts

For large loads, prefer `insert_bulk(index, items, presorted=False)`: the tree is
built bottom-up in a single native pass, which is much faster than repeated
`insert`. For an incremental rightmost-append fast path, use
`insert_sorted(index, key, data)`.

```python
import pygenogrove as pg

g = pg.Grove(500)                              # large dataset: order 500, as in the C++ tab

# Bulk load: per-index (one chromosome at a time), built bottom-up
items = [(pg.GenomicCoordinate('+', i * 100, i * 100 + 50), f"feature{i}") for i in range(1_000_000)]
g.insert_bulk("chr1", items, presorted=True)   # presorted skips the internal sort

# Rightmost-append fast path for incremental sorted inserts
g.insert_sorted("chr2", pg.GenomicCoordinate('+', 100, 200), "feat")
```

- `insert_bulk` is **per-index** — call it once per chromosome / contig.
- Pass `presorted=True` only when `items` is already sorted; otherwise leave it
  `False` and the call sorts for you. From pygenogrove 0.11.0 the call checks the order and
  raises `ValueError` for a list that is not ascending, or for a key below the largest key
  already in the index, so `presorted=True` saves only the sort. `insert_sorted` makes no check.
- `insert_bulk` releases the GIL around the native build. A single `insert` or
  `insert_sorted` keeps it (see below).
- Python `insert_bulk` sorts by default, like C++ `insert_data(index, data, gst::bulk)`. Pass
  `presorted=True` for input that is already sorted, like C++ `gst::sorted, gst::bulk`.

### Tree Order, Chromosome Indexes and Queries

The tree order is the constructor argument, and the same size guidance as the C++ tab applies:
`pg.Grove(500)` for a large dataset (as in the bulk example above). Use the chromosome name as the
index, and pass it to `intersect` so only that tree is searched. The query examples below use a
new, small grove (order 100):

```python
import pygenogrove as pg

g = pg.Grove(100)
g.insert_sorted("chr1", pg.GenomicCoordinate('+', 100, 200), "feat")

hits = list(g.intersect(pg.GenomicCoordinate('*', 100, 200), "chr1"))   # chr1 only
all_hits = g.intersect(pg.GenomicCoordinate('*', 100, 200))             # every chromosome
```

Already covered: sorted versus unsorted insertion is `insert_sorted` versus `insert` above, and
the timing and node-utilisation figures in the C++ tab hold for the same native build.

### Compression, Memory, Graph and Serialization

Readers detect plain and gzip/BGZF files themselves, so `pg.BedReader("data.bed.gz")` and
`pg.BedReader("data.bed")` both work. Keys are held in stable storage that lives as long as the
grove, until you call `compact()`. Clear the graph when you no longer need its edges, and save or
load a grove for faster startup. Continuing from the order-100 grove `g` above:

```python
g.clear_graph()                          # frees edge memory, keeps keys
g.serialize("grove_data.gg")             # tree, keys, order, external keys and edges
loaded = pg.Grove.deserialize("grove_data.gg")
```

### Benchmarking

The C++ benchmark inserts 1,000,000 sorted intervals one by one. The Python version does the same
with `insert_sorted` and times it:

```python
import time

g = pg.Grove(100)
N = 1_000_000
start = time.perf_counter()
for i in range(N):
    g.insert_sorted("chr1", pg.GenomicCoordinate('+', i * 100, i * 100 + 50), f"feature{i}")
seconds = time.perf_counter() - start
print(f"Inserted {N} intervals in {seconds * 1000:.0f} ms")
print(f"Rate: {N / seconds:.0f} insertions/second")
```

The best-practice summary at the end of the C++ tab applies unchanged; for Python, the bulk,
chromosome and GIL guidance above is the short form.

### Threading & the GIL

pygenogrove releases the Python GIL around its I/O-bound native work, so multiple
Python threads can run during that native work.

**Calls that RELEASE the GIL** (other Python threads run during the native work):

- File readers `__next__`: `BedReader` / `GffReader` / `BamReader` / `VcfReader` /
  `FastaReader` (disk read + htslib/parse).
- `FastaIndex` — construction (builds a missing `.fai`) and both `fetch` overloads
  (`fetch` on a shared handle is additionally serialized by a per-handle lock).
- `Grove.serialize` / `Grove.deserialize` / `Grove.to_sif` and `GroveView.open` (file + zlib).
- `Registry.serialize` / `Registry.deserialize` (mutex-protected file I/O).
- `insert_bulk` — around the C++ build loop.
- `intersect` and the non-predicate `flanking(query, index)` — pure C++ traversal.
- `remove_key` / `compact` — pure C++ rebalance / rebuild.

**Calls that KEEP the GIL** (and why):

- Single `insert` / `insert_sorted` — short, hot operations.
- The graph accessors (`get_neighbors`, `get_edges`, …) — they build Python lists.
- The predicate-callback methods `flanking(..., predicate)` / `get_neighbors_if` /
  `get_in_neighbors_if` / `link_if` / `link_with` / `remove_edges_if` — their C++
  re-enters Python, so the GIL is required.

:::{warning}
**Thread-safety contract:** a genogrove object (reader / grove / view) is **not**
internally synchronized. The safe pattern is **one object per thread** — e.g. a
pool where each worker has its own reader / grove, overlapping only the native
work. Sharing a `Grove` or `GroveView` across threads is a data race; sharing a
reader raises `RuntimeError` on the concurrent call. The one exception is
`FastaIndex`: a shared handle is safe because `fetch` is serialized by a
per-handle lock, at the cost of running one fetch at a time.
:::

Example (parallel I/O with a thread pool):

```python
from concurrent.futures import ThreadPoolExecutor
import pygenogrove as pg

def count(path):                        # each worker its own reader
    return sum(1 for _ in pg.BedReader(path))

with ThreadPoolExecutor() as ex:        # readers' disk I/O now overlaps
    totals = list(ex.map(count, bed_paths))
```

::::

:::::