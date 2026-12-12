# The `.gg` Format

This page describes what a {term}`serialized <serialization>` {term}`grove` looks like on disk,
which {term}`versions of the format <format version>` exist, the extra header the {term}`CLI` writes
in front of the grove, and the text export for graph visualisation.
You do not need any of it to save and load a grove; read it when you need to tell whether a file is
compatible, when you want to read a CLI-built index from your own code, or when you are curious how
{doc}`partial reading <partial_reading>` is possible.

## How it works

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

A `.gg` is a short plain header followed by many small blocks. Each block is compressed on its own
with {term}`zlib`, so a reader can inflate (decompress) one block without touching the others. That
is what makes partial reading possible. There is one block for each {term}`B+ tree` {term}`node`.
The {term}`external keys <external key>` (keys that are not stored in a tree node) go into
fixed-size blocks of at most 512 keys, so their block count grows with the number of external keys.
The output is a compressed binary {term}`stream`, so you cannot read it in a hex editor.

Each block has a length in front of it. A block is inflated from a buffer of exactly that length, so
the source is read from start to end. For this reason `grove::deserialize` works on non-{term}`seekable`
input streams and leaves any bytes after the grove unread.

The stream is laid out as:

1. A plain (uncompressed) header: {term}`magic`, a 3-byte type tag (see [below](#type-check-on-read)), tree {term}`order`, the index directory (one name +
   root block id per chromosome) and the block/key counts
2. One zlib-compressed block per B+ tree node, in depth-first order per index. Each node block
   starts with one 4-byte number that holds two things: the number of keys (the low 31 bits) and a
   yes/no mark for "this node is a leaf" (the highest bit). A leaf block then holds
   all its keys and payloads, then the id of the next leaf. After that it holds the edge lists
   of every key, key by key: the **outgoing** list and then the **incoming** list (other endpoint as
   `(block_id, slot)`, plus metadata when `edge_data_type != void`). An internal node block holds
   its keys, the number of children and the block id of each child, and no edge lists
3. External-key blocks. Each block holds a key count, then all its keys and payloads, then the
   outgoing and incoming edge lists of every key, in the same form as in a leaf block

Every edge therefore appears twice on disk — under its source and under its target — which is what
lets `grove_view` surface either side of an edge after paging in only one endpoint's block.

::::

::::{tab-item} {{ py_tab }}
:sync: py

A `.gg` is a short plain header followed by many small blocks. Each block is compressed on its own
with {term}`zlib`, so `GroveView` can inflate (decompress) just the blocks a query needs. There is
one block for each {term}`B+ tree` {term}`node`. The {term}`external keys <external key>` go into
fixed-size blocks of at most 512 keys, so their block count grows with the number of external keys.
A file written by `serialize()` is byte for byte the stream the C++ library writes; pygenogrove adds
nothing of its own.

The stream is laid out as:

1. A plain (uncompressed) header: {term}`magic`, a 3-byte type tag (see [below](#type-check-on-read)), tree {term}`order`, the index directory (one name +
   root block id per chromosome) and the block/key counts
2. One zlib-compressed block per B+ tree node, in depth-first order per index. Each node block
   starts with one 4-byte number that holds two things: the number of keys (the low 31 bits) and a
   yes/no mark for "this node is a leaf" (the highest bit). A leaf block then holds
   all its keys and payloads, then the id of the next leaf. After that it holds the edge lists
   of every key, key by key: the **outgoing** list and then the **incoming** list (other endpoint as
   `(block_id, slot)`, plus metadata on the edge-carrying `Grove` / `NumericGrove` / `KmerGrove`).
   An internal node block holds its keys, the number of children and the block id of each child,
   and no edge lists
3. External-key blocks. Each block holds a key count, then all its keys and payloads, then the
   outgoing and incoming edge lists of every key, in the same form as in a leaf block

The only Python-specific detail is that payloads and edge metadata of the universal `Grove` are
stored as JSON text. Every edge appears twice on disk — under its source and under its target —
which is what lets `GroveView` follow an edge from either end after paging in only one endpoint's
block.

::::

:::::

## Type check on read

Right after the {term}`magic`, the stream records three things: the key kind (`interval`,
`genomic_coordinate`, `numeric`, `kmer` or `custom`), whether the grove has a payload, and whether
it has edge metadata. A reader compares these with its own types before it parses any block. On a
difference, C++ `grove::deserialize` and `grove_view::open` throw `std::runtime_error`, and Python
raises `RuntimeError`. The message names both types:

```text
grove_view: grove stream was written with key type interval, with data, with edge data, reader expects key type genomic_coordinate, with data, no edge data
```

(`deserialize` starts the message with `Failed to deserialize grove`.)

The tag does not record the payload type or the edge type themselves. Two groves with the same key
kind and the same payload and edge presence have the same tag, so the reader cannot tell them apart.
All key types you write yourself use the kind `custom`, so two of them also look the same. Match
the types to the grove that wrote the file, as before.

## Checks on a damaged file

Both C++ readers check the structure of a file and throw `std::runtime_error` when it is damaged or
was forged (genogrove 0.27.1 and later; in Python a `RuntimeError`, from pygenogrove 0.10.1). A
file that `serialize` wrote meets these rules, with one exception that the list marks:

- A tree may have at most **128 levels below its root** (`tree is too deep`). A real tree is about
  log2(keys) levels deep.
- An internal node block must hold at least one key (`internal node has no keys`).
- The `next` link of a leaf must point to the leaf to its right, and each block must have exactly
  one parent.
- A block length and the counts in the header must fit in the file.
- The header must agree with itself: an order of 3 or more (`order must be >= 3`), no index name
  two times (`duplicate index name`) and no two indexes with the same root block
  (`two indices share a root block`).
- An external-key block holds at most 512 keys (`external block key count exceeds limit`).
- Each edge must point to a key that exists (`invalid edge target`, or
  `invalid external edge target` for an {term}`external key`). `grove::deserialize` checks each
  edge while it loads. A {term}`view` checks an edge only when a graph query follows it, so an
  overlap query that succeeds does not show that the edges of its hits are good.
- A block must inflate to at most **1 GiB** (`inflate failed: decompressed block exceeds size
  limit`). **This is the exception:** `serialize` does not check the size of a block, so it can
  write a block that no reader loads. A block holds the keys, payloads and edge lists of one node
  (or of 512 external keys), so only very large payloads or very long edge lists reach this limit
  (1 GiB is 1024 × 1024 × 1024 bytes). If a file of yours fails with this message, build the grove
  with a smaller {term}`order`, so that each node holds fewer keys, or store smaller payloads.

A {term}`view` makes one more check, which `grove::deserialize` does not make: the trees must be
stored one after the other from the first block (`no tree starts at the first block`, `a tree
does not end where the next one starts`; genogrove 0.28.0 and later). `serialize` always writes
them in this way.

A key with bad values is a different error: the key type rejects it while it is decoded, for
example `std::invalid_argument` from an `interval` whose start is after its end. Catch
`std::exception` to cover both.

`grove::deserialize` checks the whole file while it loads. A view checks the header when it opens
the file and each block when a query first reaches it, so a query that succeeds shows only that
the blocks it read are good, not the whole file; see {doc}`partial reading <partial_reading>`.

A {term}`view` on `interval` or `genomic_coordinate` keys can miss two faults that
`grove::deserialize` rejects: a `next` link that points to the wrong later leaf, and a wrong child
link inside a block. The cause is that a view makes the exact check of a `next` link only when a
query reads that link. A full `intersect` on `numeric` or `kmer` keys reads it. A query on
`interval` or `genomic_coordinate` keys does not (genogrove 0.28.0 and later; in Python from
pygenogrove 0.11.0). On any key type, `overlaps_any` can finish before it reaches the link, and
`flanking` never reads a `next` link. For a link that it does not read, a view checks only that the link points to a later block.

`grove::deserialize` reads every block and rejects a child id that is not valid, a block with two
parents, a tree that is too deep, and a `next` link that does not point to the leaf to the right.
It does not check that the keys of an internal block agree with the keys of its children.

## Format versions and compatibility

The stream format is versioned as `format_major.format_minor` (the numbers appear in the
[`.gg` file header](#the-gg-file-header) the CLI writes). The current format is **0.4**.

| Format | genogrove | Payload |
|---|---|---|
| 0.1 | < 0.25.0 | Whole file a single zlib stream |
| 0.2 | 0.25.0 – 0.26.0 | Block-structured (per-node blocks, external-key chunks); edges recorded under their source only |
| 0.3 | 0.26.1 – 0.26.4 | Block-structured; each key records its outgoing **and** incoming edge lists, enabling reverse traversal in a view |
| 0.4 | 0.27.0+ | Fixed-width little-endian layout; the stream header carries a type tag (key kind, data present, edge data present) |

:::{warning}
**No serialization back-compat.** A build reads exactly one format: v0.27.0+ rejects 0.1, 0.2 and
0.3 `.gg` files, which must be regenerated (re-run {doc}`genogrove idx </cli>`, or build the grove again from the source data and save it).
While `format_major == 0` the format is still evolving and may break again.
:::

:::{warning}
**genogrove 0.28.0 changed two payloads without a new format number.** The format stays 0.4, but:

- **CLI indexes.** A BED or GFF/GTF index that `genogrove idx` wrote with 0.27.x or earlier is
  rejected with a clear error: `this .gg file is an index of an older layout ... please re-create
  the index` (see the `payload_type` byte [below](#the-gg-file-header)). Run `genogrove idx` again.
- **A grove of `gff_entry` that your own code saved with `serialize`.** `gff_entry` stores its
  attributes in a new form (see {doc}`../io/gff`). Such a file has no `payload_type` byte, so
  0.28.0 **does not reject** a file from 0.27.x and gives no such error: the load fails with a
  general `std::runtime_error`, or it gives wrong records. A program built with 0.27.x still reads
  the file. For 0.28.0, build the grove again from the GFF/GTF file. Do not load the old file with
  0.28.0 and save it: that writes the wrong records. (A file from 0.26.x or earlier has an older
  format number and is rejected, see above.)
:::

:::{warning}
**Build the index again if you inserted unsorted data with genogrove 0.25.5 or older.** Those
releases put out-of-order inserts in the wrong place in trees deeper than two levels, so
`intersect()` never returned some keys. Version 0.25.6 fixed this, but the fix does **not** repair a
file that already exists: an affected `.gg` loads as before. Build such an index again from the
source data, or keep using the genogrove version that wrote it. To see which version you have, run
`genogrove --version`, or `python -c "import pygenogrove; print(pygenogrove.__genogrove_version__)"`
for the genogrove version inside pygenogrove.
:::

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

The public signatures — `serialize(std::ostream&)` / `deserialize(std::istream&)` — have not
changed across these versions. `deserialize` throws `std::runtime_error` for a stream it cannot
read, and the message tells the two cases apart:

- **Not a grove stream** (a wrong id, or a stream shorter than four bytes):
  `Failed to deserialize grove: not a grove stream (magic mismatch)`
- **A grove stream of another format version**: `Failed to deserialize grove: unsupported grove
  stream format version 0.3 (this build supports 0.4); please re-create the index`. The message
  names the version of the stream and the version that the build reads.

`grove_view` gives the same two messages with the prefix `grove_view`.

::::

::::{tab-item} {{ py_tab }}
:sync: py

`serialize(path)` / `Grove.deserialize(path)` have not changed across these versions. pygenogrove
0.10.0 and later write and read format 0.4; a file of an older format fails in `deserialize` with
`RuntimeError`. From pygenogrove 0.10.1 the message says whether the file is not a grove stream at
all, or a grove stream of another format version, with the two texts of the {{ cpp_tab }} tab.

**`GffGrove` files and pygenogrove 0.11.0.** pygenogrove 0.11.0 contains genogrove 0.28.0, so the
warning about genogrove 0.28.0 above applies to it: a `GffGrove` file that
`GffGrove.serialize(path)` wrote with pygenogrove 0.10.1 or earlier **cannot be read with 0.11.0**.
The file has no mark that shows its age, so 0.11.0 does not reject it with a clear message:
`GffGrove.deserialize` fails with a general `RuntimeError`, or it returns records with wrong
attributes. Build the grove again from the GFF/GTF file with 0.11.0. Do not load an old file with
0.11.0 and save it. Files of `Grove`, `BedGrove`, `NumericGrove` and `KmerGrove` are not
affected.

**`GffGrove` files of pygenogrove 0.10.0 and 0.10.1.** These two versions contain genogrove
0.27.x. From 0.10.1 a `GffEntry` keeps every
value of a repeated attribute (see {doc}`../io/gff`), and a file that `GffGrove.serialize(path)`
wrote stores them all. The format stays 0.4, so the two versions open the files of each other with
no error:

- pygenogrove 0.10.0 reads a file from 0.10.1, but it gets only the first value of a repeated name.
  The other values are lost with no warning.
- pygenogrove 0.10.1 reads a file from 0.10.0. Each name has a list with one value: the last value
  of a repeated name, because 0.10.0 kept only that one. To get every value, build the grove again
  from the GFF/GTF file with 0.10.1.

In short: read a `GffGrove` file with the version that wrote it. A file from 0.10.0 or 0.10.1 is
for those two versions only; from 0.11.0, build it again
(see [Checking your version](../installation.md#checking-your-version)).

::::

:::::

## The `.gg` file header

Every `.gg` file produced by the {doc}`CLI </cli>`'s `idx` subcommand begins with a **12-byte plain
(uncompressed) header** written before the grove stream. Because it is uncompressed, a `.gg` file
can be identified and validated without decompressing first. In a terminal, `xxd -l 12 index.gg`
prints the twelve header bytes with the letters `GROV` visible on the right. The `isec -i` and `match -i` subcommands validate this header before
reading the grove. A file written by `serialize` directly has **no** such header.

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 4 | `magic` = `"GROV"` | inspectable via `xxd` |
| 4 | 1 | `format_major` = 0 | pre-1.0; any change may break compatibility |
| 5 | 1 | `format_minor` = 4 | see [Format versions](#format-versions-and-compatibility) |
| 6 | 1 | `lib_major` | informational |
| 7 | 1 | `lib_minor` | informational |
| 8 | 1 | `lib_patch` | informational |
| 9 | 1 | `payload_type` | `0x04` = GFF, `0x05` = BED; `0x01` to `0x03` are retired (see below) |
| 10 | 2 | `reserved` | zero |

What follows the header depends on the payload type:

- **GFF/GTF index (`0x04`)** — the grove stream, a `grove<interval, gff_entry, std::string>` that
  holds the {ref}`linked gene model <gff-gtf-index-the-linked-gene-model>`.
- **BED index (`0x05`)** — first the chromosome names (a serialized `registry<std::string>`), then
  the grove stream. Each record stores the number of its chromosome name and columns 4 and up of the
  BED line as one text. This payload is a type of the CLI, not `gio::bed_entry`.

The values `0x01` (BED index, genogrove 0.27.x and earlier), `0x02` and `0x03` (older GFF/GTF
indexes) are retired. A file with one of them is rejected with `this .gg file is an index of an
older layout (payload type N), which is no longer supported; please re-create the index`.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

The header API lives in `genogrove::io` and is declared in `genogrove/io/gg_format.hpp` as:

```cpp
enum class gg_payload_type : uint8_t { GFF = 0x04, BED = 0x05 };

struct gg_header {
    static constexpr std::size_t SIZE = 12;
    uint8_t format_major, format_minor;
    uint8_t lib_major, lib_minor, lib_patch;
    gg_payload_type payload_type;
};
```

Methods:

- `static gg_header current(gg_payload_type payload_type)` — a header stamped with the current
  library version and the given payload type; use it on the writer side
- `void write(std::ostream& os) const` — write the 12 bytes; throws `std::runtime_error` if the
  stream reports an error
- `static gg_header read(std::istream& is)` — read and validate; throws `std::runtime_error` on a
  header shorter than 12 bytes, a
  bad magic value, an unsupported `(format_major, format_minor)` pair, a retired `payload_type`
  (an index of an older layout), or an unknown `payload_type`.
  Library-version differences (`lib_*`) are **informational only** and never cause rejection

The example below needs a GFF/GTF `index.gg` from the CLI. Build it in a terminal with
`genogrove idx genes.gtf -o index.gg` (see the {doc}`CLI page </cli>`). To read a CLI-built
GFF/GTF index from your own code, read the header first and then the grove from the same stream, or
open a `grove_view` with `data_offset = gio::gg_header::SIZE`:

```cpp
#include <genogrove/io/gg_format.hpp>
#include <genogrove/io/gff_reader.hpp>
#include <genogrove/structure/grove/grove.hpp>
#include <fstream>

namespace gdt = genogrove::data_type;
namespace gio = genogrove::io;
namespace gst = genogrove::structure;

std::ifstream in("index.gg", std::ios::binary);
const auto header = gio::gg_header::read(in);          // validates, leaves `in` at the grove
if (header.payload_type == gio::gg_payload_type::GFF) {
    auto g = gst::grove<gdt::interval, gio::gff_entry, std::string>::deserialize(in);
}
```

A GFF/GTF index is a `grove<interval, gff_entry, std::string>`. The `std::string` edge type holds
the edge texts of the gene model (`transcript`, `first:<id>`, `next:<ids>`) and the texts of
[`idx --links`](../../cli.md#links-attaching-graph-edges).

A **BED index cannot be read this way**: its payload is a type of the CLI, and the chromosome names
stand between the header and the grove. Query a BED index with `genogrove isec` or `genogrove
match`, or build your own grove from the BED file (see {doc}`../grove/loading_data`).

::::

::::{tab-item} {{ py_tab }}
:sync: py

pygenogrove has no header API, and **a CLI-built index cannot currently be read from Python**.
`Grove.deserialize()` expects a bare grove stream, and although `GroveView.open()` can skip the
header with `data_offset=12`, the CLI saves its keys and edge labels in a different form than the
Python views expect (the CLI uses the C++ `interval` key and text edge labels; `BedGroveView` and
`GffGroveView` expect `GenomicCoordinate` keys and edges with no label). The key kinds differ, so
such an open fails with a `RuntimeError` (see [Type check on read](#type-check-on-read)). Views
bound to the CLI's types are requested in
[pygenogrove#117](https://github.com/genogrove/pygenogrove/issues/117).

Until then, build the index from Python and read it with the matching view. The example needs a
BED file called `features.bed` in the current directory (any BED file with `chr1` records works):

```python
import pygenogrove as pg

g = pg.BedGrove(100)
g.insert_bulk("chr1", [e for e in pg.BedReader("features.bed") if e.chrom == "chr1"])
g.serialize("features.gg")

view = pg.BedGroveView.open("features.gg")
```

A change to the 12-byte file header (such as the payload types of genogrove 0.28.0, see
[Format versions and compatibility](#format-versions-and-compatibility)) does not affect Python
files: `serialize()` never wrote a header, so no pygenogrove file is invalidated by it.

::::

:::::

## SIF export (visualisation)

A grove can be exported as **{term}`SIF`** (Simple Interaction Format) text for visualisation in
tools such as Cytoscape (a network-visualisation program). The output is tab-separated and uses
three interaction types: `nodelink` (internal node → child), `leaflink` (leaf → next leaf) and
`keylink` (key → {term}`graph overlay` neighbour). An empty grove produces no output. A grove
whose trees have one leaf each and that has no edges also produces no output, because it has none
of the three links. The export writes the edges of the indexed keys only: an edge whose **source**
is an {term}`external key` is not written.

:::{warning}
The chromosomes may come out in a different order each time the program runs: index iteration
order is **not stable across runs**, because the grove keeps its indexes in a hash map, which has no
fixed iteration order. Treat the output as a *set* of interactions rather than an ordered list.
:::

To look at the graph, open Cytoscape and choose *File → Import → Network from File*, then pick the
`.sif` file.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

Two {term}`const` {term}`overloads <overload>` are available:

```cpp
// Whole-grove export: walks the grove's own roots, no node pointer needed.
void grove_to_sif(std::ostream& os) const;

// Per-tree primitive: visualize a single tree given its root node.
void grove_to_sif(std::ostream& os, const node<key_type, data_type>* root) const;
```

Both are stream-only by design, mirroring `serialize()` / `deserialize()` — there is intentionally
**no** path overload, so wrap your own `std::ofstream`. With `my_grove` from the
{doc}`saving example <index>`:

```cpp
#include <fstream>

std::ofstream out("grove.sif");
my_grove.grove_to_sif(out);   // writes every indexed tree
```

The grove of the saving example has two keys in one leaf and no edges, so this `grove.sif` is
**empty**; that is not an error. After `my_grove.add_edge(a, b)` between its two keys, the file
holds one line: `[100,200]`, `keylink` and `[300,400]`, separated by tabs.

::::

::::{tab-item} {{ py_tab }}
:sync: py

`to_sif(path)` writes the whole grove to a file and is available on every grove class. It
{term}`releases the GIL <GIL>`. There is no per-tree variant. With `g` from the
{doc}`saving example <index>`:

```python
g.to_sif("grove.sif")
```

The grove of the saving example has two keys in one leaf and no edges, so this `grove.sif` is
**empty**; that is not an error. After `g.add_edge(a, b)` between its two keys, the file holds one
line: the two keys with `keylink` between them, separated by tabs.

::::

:::::