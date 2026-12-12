# Removing Keys

Removing a {term}`key` unlinks it from its tree and drops every graph {term}`edge` that touched it,
but it does **not** free the key's storage slot (the place in the grove's memory where the key
lives): the grove keeps slots in place so that the {term}`handles <key>` of all *other* keys stay
valid. When many removals have accumulated, `compact()` ({term}`compact`) rebuilds the storage and
reclaims the dead slots — at the cost of invalidating every indexed key handle you still hold.

## Removing a key

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

`remove_key(index, key)` takes the {term}`index` name and a key handle (from an insert or a query).
It returns `true` if the key was found and removed, `false` otherwise (unknown index, null
{term}`pointer`, or a key not in that index's tree). With the includes and aliases from
{doc}`inserting`:

```cpp
gst::grove<gdt::interval, std::string> my_grove(100);
auto* k = my_grove.insert_data("chr1", gdt::interval{100, 200}, "gene1");

bool removed = my_grove.remove_key("chr1", k);   // true

// Typical use: prune by a property of the payload (here: drop every key named "gene2")
my_grove.insert_data("chr1", gdt::interval{300, 400}, "gene2");
auto results = my_grove.intersect(gdt::interval{0, 1000000}, "chr1");
for (auto* key : results.get_keys()) {
    if (key->get_data() == "gene2") {
        my_grove.remove_key("chr1", key);
    }
}
```

Removing while looping over the result is safe: the result holds its own list of handles, and
removing one key does not invalidate the others.

The tree rebalances itself (a {term}`node` left too empty borrows from a neighbour or merges with
it, repeating upwards as needed, and a root with a single child is collapsed), and all incoming and
outgoing graph edges of the key are dropped, so there is no need to call `remove_edge` /
`remove_all_edges` ({doc}`/guide/graph/editing`) first. The key stays in the grove's storage as a
dead slot.

::::

::::{tab-item} {{ py_tab }}
:sync: py

`remove_key(index, key)` takes the index name and a `Key` (from an insert or a query). It returns
`True` if the key was found and removed, `False` otherwise (unknown index, `None`, or a key not in
that index's tree).

```python
import pygenogrove as pg

g = pg.Grove(100)
k = g.insert("chr1", pg.GenomicCoordinate("+", 100, 200), "gene1")

g.remove_key("chr1", k)        # True

# Typical use: prune by a property of the payload (here: drop every key named "gene2")
g.insert("chr1", pg.GenomicCoordinate("+", 300, 400), "gene2")
for key in g.intersect(pg.GenomicCoordinate("*", 0, 1000000), "chr1"):
    if key.data == "gene2":
        g.remove_key("chr1", key)
```

Removing while looping over the result is safe: the result holds its own list of handles, and
removing one key does not invalidate the others.

The tree rebalances itself and every graph edge touching the key is dropped, so there is no need to
call `remove_all_edges` first. The key stays in the grove's storage as a dead slot. `remove_key`
{term}`releases the GIL <GIL>`, so other Python threads keep running while it works.

::::

:::::

## Reclaiming storage (`compact`)

`compact()` rebuilds the key storage so it holds exactly the live keys, remapping the graph edges to
the moved keys. It is O(N + E) — its cost grows with the number of keys plus the number of edges —
and runs only when you call it. The edges of each key keep their order, with one exception: on a
grove that was loaded from a file ({term}`deserialize`), `compact()` can change the order of a
key's incoming edges. Do not depend on that order after `compact()` on such a grove (see
{doc}`/guide/graph/navigating`).

:::{warning}
`compact()` **invalidates every indexed key handle** obtained earlier from inserts, queries or graph
navigation. Call it only when no code still holds such a handle, and rediscover keys through a fresh
query afterwards. Handles of **{term}`external <external key>`** (graph-only) keys are unaffected.
:::

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

Continuing from above (`std::cout` needs `#include <iostream>`; `my_grove` is the grove from the
removal example, after many inserts and removals):

```cpp
// ... many insert / remove cycles ...

std::cout << "Live indexed keys: " << my_grove.indexed_vertex_count() << "\n";
std::cout << "Storage slots:     " << my_grove.key_storage_size()     << "\n";

my_grove.compact();   // all key pointers from before this line are now dangling (invalid)

// rediscover keys with a fresh query
auto fresh = my_grove.intersect(gdt::interval{0, 1000000}, "chr1");
```

`key_storage_size()` also counts the internal separator keys a {term}`B+ tree` needs (the signpost
keys in its internal nodes that route a search), so it is larger than `indexed_vertex_count()` even
without removals as soon as a tree has internal nodes; compaction pays off once removed keys
dominate the difference. ("Vertex" is the graph word for a key: `indexed_vertex_count()` counts the
keys the trees hold.)

If `compact()` throws (copying a key can throw, for example when memory runs out), **the grove is
left unchanged** (genogrove 0.27.1 and later): it copies all keys first and switches to the new
storage only when nothing more can throw. This is different from the inserts, after which a grove
must be discarded (see {doc}`inserting`).

::::

::::{tab-item} {{ py_tab }}
:sync: py

Continuing from above (`g` is the grove from the removal example, after many inserts and
removals):

```python
# ... many insert / remove cycles ...

print("Live indexed keys:", g.indexed_vertex_count())
print("Storage slots:    ", g.key_storage_size())

g.compact()                    # all Keys from before this line are now invalid

# rediscover keys with a fresh query
fresh = g.intersect(pg.GenomicCoordinate("*", 0, 1000000), "chr1")
```

`key_storage_size()` also counts the internal separator keys a B+ tree needs (the signpost keys in
its internal nodes that route a search), so it is larger than `indexed_vertex_count()` even
without removals as soon as a tree has internal nodes; compaction pays off once removed keys
dominate the difference. `compact()`
releases the GIL.

::::

:::::

## Counting what is stored

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

- `indexed_vertex_count()` — keys in the B+ trees (what `intersect` can find)
- `external_vertex_count()` — graph-only keys added with `add_external_key`
- `vertex_count()` — the two together
- `key_storage_size()` — storage slots in use: live keys + separator keys + dead slots

::::

::::{tab-item} {{ py_tab }}
:sync: py

- `len(g)` / `size()` / `indexed_vertex_count()` — keys in the B+ trees (what `intersect` can find)
- `external_vertex_count()` — graph-only keys added with `add_external_key`
- `vertex_count()` — the two together
- `key_storage_size()` — storage slots in use: live keys + separator keys + dead slots

::::

:::::

## Checking a key handle (`owns`)

A handle is only good for the grove that returned it, and only while its key is live. The graph
calls (`add_edge`, `link_if`, `link_with`) store the handles they get and check only that they are
not null. An edge to a key of **another grove**, or to a key that was **removed**, is read later
after its storage is gone.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

In C++ the caller is responsible for the lifetime of a pointer, so the check is optional.
`owns(key)` (genogrove 0.27.2 and later) is the check for code that cannot trust its pointers, for
example a language binding that must raise an error and not crash:

```cpp
#include <stdexcept>

using grove_t = gst::grove<gdt::interval, std::string>;
using gkey_t  = gdt::key<gdt::interval, std::string>;   // not `key_t`: the system headers use that name

void checked_add_edge(grove_t& g, gkey_t* source, gkey_t* target) {
    if (!g.owns(source) || !g.owns(target)) {
        throw std::invalid_argument("key does not belong to this grove, or was removed");
    }
    g.add_edge(source, target);
}
```

`bool owns(const key* k) const noexcept` (`noexcept`: the call never throws) returns:

- `true` for a live key of this grove: an indexed key that is linked in a tree, or an
  {term}`external key`;
- `false` for a null pointer, a key of another grove (or of a `grove_view`), a key that
  `remove_key()` unlinked, and an internal separator key.

It does not tell which index a key is in.

**Cost** (genogrove 0.27.3 and later). The first call scans all live keys into a set of addresses,
which is O(N). Each later call is one lookup in that set. The grove keeps a built set current: an
insert, `remove_key()` and `add_external_key()` each change one entry. `compact()` empties it,
so the first call after `compact()` scans again. A check for each of E edges on N keys therefore
costs O(N + E), and the check is cheap enough to run for every edge.

**Memory.** A grove on which `owns()` was never called holds an empty set. After the first call
the set holds one entry for each live key. `compact()` empties it, and the next `owns()` call
builds it again. The set moves with the grove: after `std::move`, the destination grove has it.
Keep this in mind for a very large grove.

**Rules:**

- **Do not keep key pointers across `compact()`.** `owns()` compares addresses only. An old pointer
  can compare equal to a different live key when its address is used again. Find the keys again
  with a query.
- **Do not call `owns()` from two threads at the same time on one grove.** It is `const`, but the
  first call, and the first call after `compact()`, write the set (see
  {doc}`/guide/thread_safety`).
- **Change keys through the grove only.** The set does not see a leaf that was edited directly
  through `get_root_nodes()`.

::::

::::{tab-item} {{ py_tab }}
:sync: py

A `Key` keeps its grove alive, so a handle cannot outlive its grove. Two rules keep every handle
valid: use a `Key` only with the grove that returned it, and drop every `Key` you hold after
`remove_key` on it or after `compact()`. Find the keys again with a query when you need them.

Already covered by `add_edge`, `link_if` and `link_with`: from pygenogrove 0.11.0 they make the
`owns` check of the C++ tab themselves and raise `ValueError` for a key of another grove, a key
from a `GroveView` or a removed key (see {doc}`/guide/graph/building`). A handle from before
`compact()` is not always detected, so the second rule above stays.

::::

:::::