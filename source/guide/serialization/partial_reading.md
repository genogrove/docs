# Partial Reading

Loading a {term}`.gg file` with {term}`deserialize` reads the whole file into memory. For a large
index that you only want to query a few times, that is wasteful. A **{term}`view`** opens the file,
reads only the small directory at its start and the length of each block, and then pages in just
the blocks a query walks — the path down the {term}`tree <B+ tree>` plus the leaves that overlap —
caching them for the view's lifetime. The result of a query is the same as from the fully loaded {term}`grove`.

A view is **read-only**: it has no insert and no serialize. It complements, rather than replaces,
the {term}`eager` grove, which remains the builder and the load-it-all reader. The {term}`CLI`'s
`isec --in-place` is built on it — see the [CLI reference](../../cli.md#in-place-querying).

The snippets below continue from one another: each section reuses the `view` opened in
[Opening a view](#opening-a-view) and, later, the `hits` from [Querying](#querying). The first
snippet opens `grove.gg`, the file that the {doc}`saving example <index>` writes. Run that example
first, or use any grove file of your own.

## Opening a view

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

`genogrove::structure::grove_view` takes the same three {term}`template` parameters as `grove`;
they must match the grove that wrote the file. `open` takes a **file path** because partial reading
seeks to individual block offsets, which needs a {term}`seekable` source.

```cpp
#include <genogrove/structure/grove/grove_view.hpp>
#include <genogrove/data_type/interval.hpp>

namespace gdt = genogrove::data_type;
namespace gst = genogrove::structure;

// A plain file written by grove::serialize()
auto view = gst::grove_view<gdt::interval, std::string>::open("grove.gg");
```

The second argument, `data_offset`, is the byte offset at which the grove stream starts. It defaults
to `0`, which is right for a file written by `grove::serialize`. A `.gg` written by the
{doc}`CLI </cli>` starts with a 12-byte {doc}`file header <format>`, so pass `gio::gg_header::SIZE`
to skip it. Check the header first: `open` does not read the bytes it skips, so only
`gg_header::read` rejects an index from an older genogrove.

```cpp
#include <genogrove/io/gg_format.hpp>
#include <genogrove/io/gff_reader.hpp>
#include <fstream>
#include <stdexcept>

namespace gio = genogrove::io;

// A GFF/GTF index written by `genogrove idx genes.gtf -o index.gg` (see the CLI page):
// interval keys, gff_entry payloads, string edge labels.
// read() throws std::runtime_error for a file that is not a .gg file of this version.
{
    std::ifstream in("index.gg", std::ios::binary);
    if (gio::gg_header::read(in).payload_type != gio::gg_payload_type::GFF) {
        throw std::runtime_error("index.gg is not a GFF/GTF index");
    }
}
auto cli_view = gst::grove_view<gdt::interval, gio::gff_entry, std::string>::open(
    "index.gg", gio::gg_header::SIZE);
```

This works for a GFF/GTF index. A BED index of the CLI has its chromosome names between the header
and the grove and a payload type of the CLI, so query it with `genogrove isec` (see {doc}`format`).

`open` throws `std::runtime_error` (an {term}`exception`) on a missing file, a bad {term}`magic`
value, a non-seekable or truncated {term}`stream`, or a malformed directory: for example two
indexes with the same name, or a block whose length runs past the end of the file. Assign the
result of `open()` to a variable, as above, and keep using that variable. You cannot copy or move a
view.

`open` reads the directory and the length in front of each block, but not the blocks themselves.
Its cost therefore grows with the number of blocks, and it cannot find damage inside a block. The view checks each
block when a query first reaches it. **A query on a damaged file can therefore throw
`std::runtime_error` too**, although `open` succeeded; {doc}`format` lists the checks.

::::

::::{tab-item} {{ py_tab }}
:sync: py

There is one view class for each grove class. Open a file with the view class that matches the
grove class that wrote it (see {doc}`/guide/grove/index` for the grove classes):

- `Grove` → `GroveView`
- `NumericGrove` → `NumericGroveView`
- `KmerGrove` → `KmerGroveView`
- `BedGrove` → `BedGroveView`
- `GffGrove` → `GffGroveView`

Each view returns the {term}`Key <key>` / {term}`QueryResult` types of its grove. `open` takes a **file path** because partial
reading seeks to individual block offsets, which needs a {term}`seekable` source.

```python
import pygenogrove as pg

# A file written by Grove.serialize()
view = pg.GroveView.open("grove.gg")
```

```python
GroveView.open(path: str, data_offset: int = 0) -> GroveView
```

`data_offset` is the byte offset at which the grove stream starts; `0` is right for a file written
by `serialize()`. Pass a non-zero offset only for a `.gg` that has something in front of the grove
stream, such as the 12-byte {doc}`file header <format>` the {doc}`genogrove CLI </cli>` writes.
`open` raises `RuntimeError` (an {term}`exception`) on a missing file, a bad {term}`magic` value, a
non-seekable source or a malformed directory. It {term}`releases the GIL <GIL>`.

`open` reads the directory and the length in front of each block, but not the blocks themselves.
Its cost therefore grows with the number of blocks, and it cannot find damage inside a block. The
view checks each block when a query first reaches it. **A query on a damaged file can therefore
raise `RuntimeError` too**, although `open` succeeded; {doc}`format` lists the checks.

::::

:::::

## Querying

`intersect` ({term}`overlap` search) and {term}`flanking` have the same signatures and return the
same results as on the eager grove — they share the query engine. The difference is only in what
gets read: `intersect` pages in the descent path plus the overlapping leaves; `flanking` may page
in more blocks, because it can branch into both sides of the query. A flanking predicate (see
below) can increase this number.

The **first** query on an index reads some more blocks: the right edge (the rightmost node on each
level) of the tree of that index and of the tree stored before it. The view uses them to check that the trees are stored one after
the other (genogrove 0.28.0 and later; in Python from pygenogrove 0.11.0). This is done one time
for each tree, so later queries on the same index read only their own path and leaves.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

Continuing with `view` from above (add `#include <iostream>` for `std::cout`):

```cpp
#include <iostream>

// Overlap query within one index, or across every index
auto hits = view.intersect(gdt::interval{100, 200}, "chr1");
auto all  = view.intersect(gdt::interval{100, 200});

// Yes or no only: stops at the first overlapping key and builds no result
if (view.overlaps_any(gdt::interval{100, 200}, "chr1")) { std::cout << "at least one hit\n"; }

// Nearest non-overlapping neighbours on either side
auto fl = view.flanking(gdt::interval{100, 200}, "chr1");
if (fl.get_predecessor()) { std::cout << "predecessor found\n"; }   // nullptr if there is none

// Predicate-filtered flanking, applied at leaf candidates only: left-hand neighbours only
auto left_only = view.flanking(gdt::interval{100, 200}, "chr1",
    [](const gdt::interval& candidate, const gdt::interval& query) {
        return candidate.get_end() < query.get_start();
    });
if (left_only.get_predecessor()) { std::cout << "left neighbour found\n"; }
```

The optional third argument is a filter function (a {term}`predicate`, here a {term}`lambda`)
that decides which neighbour candidates count. The `flanking` predicate {term}`overload` calls
`is_compatible` for **leaf candidates only**. It never runs on the internal nodes above the leaves.
The search still uses the best neighbours found so far to skip subtrees, and a candidate that the
predicate rejects does not improve them. A strict predicate can therefore make the view read more
blocks. The result is the same as in `grove::flanking`. Either result field may be null (a {term}`pointer` to nothing); both are null if
the index is absent. See {doc}`/guide/grove/querying` for the semantics.

`overlaps_any(query, index)` (genogrove 0.28.0) returns `true` when one key or more of the index
overlaps the query, and `false` when none does or the index does not exist. It reads fewer blocks
than `intersect`, because it stops at the first hit.

::::

::::{tab-item} {{ py_tab }}
:sync: py

Continuing with `view` from above (`"*"` is the any-{term}`strand` wildcard):

```python
# Overlap query within one index, or across every index
hits = view.intersect(pg.GenomicCoordinate("*", 100, 200), "chr1")
all_hits = view.intersect(pg.GenomicCoordinate("*", 100, 200))

# Nearest non-overlapping neighbours on either side
fl = view.flanking(pg.GenomicCoordinate("*", 100, 200), "chr1")
if fl.predecessor is not None:        # fl.predecessor, fl.successor: each a Key or None
    print("predecessor found")

# Predicate-filtered flanking, applied at leaf candidates only: left-hand neighbours only.
# The predicate sees key values, not Keys.
left_only = view.flanking(pg.GenomicCoordinate("*", 100, 200), "chr1",
                          lambda cand, q: cand.end < q.start)
if left_only.predecessor is not None:
    print("left neighbour found")
```

The optional third argument is a filter function (a {term}`predicate`, here a {term}`lambda`) that
decides which neighbour candidates count. It is called for leaf candidates only, and the result is
the same as in `Grove.flanking`. A strict predicate can make the view read more blocks, because a
rejected candidate does not help to skip subtrees. Exceptions that the predicate raises propagate
out. Queries hold the GIL,
because a query pages blocks into the view's cache. See {doc}`/guide/grove/querying` for the
semantics.

A yes-or-no test is already covered by `intersect`. With a query key such as
`query = pg.GenomicCoordinate("*", 100, 200)`: `len(view.intersect(query, "chr1")) > 0`.

::::

:::::

## Following graph edges

A view can follow the {doc}`graph overlay </guide/graph/index>` too, in both directions. Following
an {term}`edge` pages in only the block that holds the other endpoint, so hopping to a key on
another chromosome costs one block load. Edge counts and {term}`edge metadata` are stored next to
the key itself, so reading them loads nothing extra.

The snippets reuse `hits` from [Querying](#querying). They are shown for a file whose grove has
edges — `grove.gg` from the {doc}`saving example <index>` has none, so there they would find
nothing to follow.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

`cli_view` is the header-skipping view from [Opening a view](#opening-a-view). The C++ tab uses it
for the edge-carrying calls because it has string edge labels; the Python tab uses `view`, because
a CLI-built index cannot be read from Python (see {doc}`format`).

```cpp
#include <iostream>   // for std::cout

for (auto* k : hits.get_keys()) {
    for (auto* nbr : view.get_neighbors(k))    { std::cout << "out: " << nbr->get_value().to_string() << '\n'; }
    for (auto* src : view.get_in_neighbors(k)) { std::cout << "in: "  << src->get_value().to_string() << '\n'; }
    std::cout << view.out_degree(k) << ' ' << view.in_degree(k) << '\n';
}

// Edge-carrying views only (edge_data_type != void), e.g. cli_view from "Opening a view"
auto cli_hits = cli_view.intersect(gdt::interval{100, 200}, "chr1");
for (auto* k : cli_hits.get_keys()) {
    auto labels = cli_view.get_edges(k);                              // std::vector<std::string>
    auto pairs  = cli_view.get_edge_list(k);                          // {target key*, label}
    auto strong = cli_view.get_neighbors_if(k,
        [](const std::string& label) { return label == "activates"; });
    std::cout << "activating: " << strong.size() << '\n';
}
```

Key pointers passed in must be ones this view produced. The key-resolving accessors (those that
return keys) throw `std::invalid_argument` on a null pointer; `get_edges` / `get_in_edges` return
an empty vector and `out_degree` / `in_degree` return `0` instead — the same split as
`graph_overlay`.

::::

::::{tab-item} {{ py_tab }}
:sync: py

The `m == "activates"` filter assumes edges whose metadata is a string label, as in the C++ tab
(see {doc}`/guide/graph/building` for adding labelled edges).

```python
for key in hits:
    for nbr in view.get_neighbors(key):      # outgoing: key -> nbr
        print("out:", nbr.value)
    for src in view.get_in_neighbors(key):   # incoming: src -> key
        print("in:", src.value)
    print(view.out_degree(key), view.in_degree(key))

    # Edge-carrying views only (GroveView, NumericGroveView, KmerGroveView)
    labels = view.get_edges(key)             # labels, parallel to get_neighbors(key)
    pairs = view.get_edge_list(key)          # [(target Key, label), ...]
    strong = view.get_neighbors_if(key, lambda m: m == "activates")
    print("activating:", len(strong))
```

Keys passed in must be ones this view produced. Every accessor raises `TypeError` if the key is
`None`. Edge metadata is the **decoded** payload, which is `None` for an edge added without one, so
guard for it in a predicate when labelled and unlabelled edges are mixed.

`get_edges`, `get_edge_list`, `get_neighbors_if` and their `get_in_*` counterparts exist only on the
**universal `GroveView`** and its point-key siblings `NumericGroveView` / `KmerGroveView`, whose
edges carry a payload. The typed `BedGroveView` / `GffGroveView` keep unlabelled edges, mirroring
`BedGrove` / `GffGrove`, so on those use `get_neighbors` / `get_in_neighbors` to traverse.

::::

:::::

## Introspection

Before querying you may want to know what the file contains; after querying you may want proof that
the read really was partial.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

```cpp
#include <cassert>

view.get_order();           // B+ tree order the file was built with
view.get_index_names();     // std::vector<std::string>, unspecified order
view.blocks_loaded();       // blocks paged in so far
view.block_count();         // total blocks in the file
assert(view.blocks_loaded() <= view.block_count());  // never more than the file holds
```

The example file `grove.gg` has only one block, so both numbers are 1 after the query. On a file
with many blocks, `blocks_loaded()` stays much smaller than `block_count()` after a query on a
small region: that is the proof of a partial read. A query that covers all keys loads all node
blocks, and the view keeps each block that it has loaded.

`get_order()` is the tree {term}`order` the grove was built with (the `100` in `grove(100)`).
`get_index_names()` reads nothing beyond the directory already loaded at `open()`. Unlike
`grove::get_root_nodes()`, which hands back live {term}`node` pointers, the view returns a copied
name list — a lazy reader has no persistent root nodes.

::::

::::{tab-item} {{ py_tab }}
:sync: py

```python
view.get_order()            # B+ tree order the file was built with
view.get_index_names()      # list[str], unspecified order
view.blocks_loaded()        # blocks paged in so far
view.block_count()          # total blocks in the file (0 for an empty grove)
assert view.blocks_loaded() <= view.block_count()    # never more than the file holds
```

The example file `grove.gg` has only one block, so both numbers are 1 after the query. On a file
with many blocks, `blocks_loaded()` stays much smaller than `block_count()` after a query on a
small region: that is the proof of a partial read. A query that covers all keys loads all node
blocks, and the view keeps each block that it has loaded.

`get_order()` is the tree {term}`order` the grove was built with (the `100` in `Grove(100)`).
`get_index_names()` reads nothing beyond the directory already loaded at `open()`. Already covered: to list
the indexes of a file, open it with a view and call `get_index_names()` on the view (the eager
`Grove` offers no such listing; see
[pygenogrove#118](https://github.com/genogrove/pygenogrove/issues/118)).

::::

:::::

## Methods

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

This list is for reference. Skip it on a first read.

`grove_view<key_type, data_type = void, edge_data_type = void>` in
`genogrove/structure/grove/grove_view.hpp`. Every method is `[[nodiscard]]` ({term}`nodiscard`).

Methods:

- `static grove_view open(const std::string& path, std::streamoff data_offset = 0)` — open a `.gg`;
  throws `std::runtime_error`
- `intersect(const key_type& query, std::string_view index)` /
  `intersect(const key_type& query)` → `query_result`; throws `std::runtime_error` on a damaged
  block
- `overlaps_any(const key_type& query, std::string_view index)` → `bool`; `true` if one key or more
  overlaps the query (genogrove 0.28.0); throws `std::runtime_error` on a damaged block
- `flanking(const key_type& query, std::string_view index)` /
  `flanking(query, index, Pred is_compatible)` → `flanking_query_result` (`get_predecessor()` /
  `get_successor()`, each a key pointer or `nullptr`)
- `get_neighbors(const key* source)` / `get_in_neighbors(const key* target)` →
  `std::vector<key*>`; throw `std::invalid_argument` on null
- `out_degree(const key* source)` / `in_degree(const key* target)` → `std::size_t`; `0` for null
- `get_order()` → `int`
- `get_index_names()` → `std::vector<std::string>`
- `blocks_loaded()` → `std::size_t`; `block_count()` → `uint32_t` block id

Edge-carrying views only (`edge_data_type != void`):

- `get_edges(const key* source)` / `get_in_edges(const key* target)` →
  `std::vector<edge_data_type>` in edge order; empty for null
- `get_neighbors_if(const key* source, Pred pred)` / `get_in_neighbors_if(const key* target, Pred pred)`
  → `std::vector<key*>` whose edge metadata satisfies `pred(const edge_data_type&)`; throw on null
- `get_edge_list(const key* source)` / `get_in_edge_list(const key* target)` →
  `std::vector<std::pair<key*, edge_data_type>>` in edge order; throw on null

::::

::::{tab-item} {{ py_tab }}
:sync: py

This list is for reference. Skip it on a first read. The view classes are `GroveView`,
`NumericGroveView`, `KmerGroveView`, `BedGroveView` and `GffGroveView`. Full signatures are in the
{doc}`Python API reference </reference/python/grove>`.

Methods:

- `GroveView.open(path, data_offset=0)` *(static)* → view; raises `RuntimeError`; releases the GIL
- `intersect(query)` / `intersect(query, index)` → `QueryResult`
- `flanking(query, index)` / `flanking(query, index, is_compatible)` → `FlankingResult`
- `get_neighbors(source)` / `get_in_neighbors(target)` → `list[Key]`; `TypeError` on `None`
- `out_degree(source)` / `in_degree(target)` → `int`; `TypeError` on `None`
- `get_order()` → `int`
- `get_index_names()` → `list[str]`
- `blocks_loaded()` / `block_count()` → `int`

`GroveView` / `NumericGroveView` / `KmerGroveView` only:

- `get_edges(source)` / `get_in_edges(target)` → `list` of metadata (or `None`) in edge order
- `get_neighbors_if(source, predicate)` / `get_in_neighbors_if(target, predicate)` → `list[Key]`
- `get_edge_list(source)` / `get_in_edge_list(target)` → `list[tuple[Key, metadata]]`

All raise `TypeError` on `None`.

::::

:::::

## Semantics

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

- **Non-copyable and non-movable** — keep the view in the variable that `open()` returned. It owns
  the file and a {term}`zlib` decompression state.
- **The block cache never evicts** — every block a query reads stays in memory until the view is
  destroyed, so memory grows with the set of blocks touched, bounded by the query footprint (the
  distinct blocks your queries reach), and never shrinks.
- **Not {term}`thread-safe`** — a query pages in blocks on demand, so use one view per thread.
- **Key pointers** a view returns point into its block cache and are valid only while the view is
  alive.
- Requires a **{term}`format <format version>` 0.4** `.gg` (genogrove v0.27.0+; see
  {doc}`format`). Match the template arguments to the grove that wrote the file. `grove_view::open`
  throws `std::runtime_error` if the key kind or the payload or edge-metadata presence differs
  ({doc}`format`); it does not check the payload or edge type itself.

::::

::::{tab-item} {{ py_tab }}
:sync: py

- **The block cache never evicts** — every block a query reads stays in memory for as long as the
  view (and any `Key` it returned) is alive, so memory grows with the set of blocks touched,
  bounded by the query footprint (the distinct blocks your queries reach), and never shrinks.
- **Not {term}`thread-safe`** — a query mutates the block cache and holds the GIL, so concurrent
  Python threads take turns on view I/O; use **one view per thread**.
- **Keys** a view returns point into its own storage and are valid only while the view is alive.
  A `Key` keeps its view alive for as long as you hold it.
- Requires a **{term}`format <format version>` 0.4** `.gg` (genogrove v0.27.0+, pygenogrove 0.10.0+;
  see {doc}`format`).
  Match the view class to the grove class that wrote the file. `open` raises `RuntimeError` if the key
  kind or the payload or edge-metadata presence differs ({doc}`format`); it does not check the class itself.

::::

:::::