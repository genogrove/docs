# BED Files

BED files list genomic intervals with up to nine optional columns. The reader accepts BED3 through
BED12 and files that **mix** record widths: a shorter line after a longer one simply has the extra
fields absent (nothing carries over from the previous record). Plain and gzip/bgzip-compressed
(`.gz`) files are detected automatically. Coordinates are **0-based half-open** `[start, end)`;
`to_interval()` and `to_coordinate()` convert a record to a {term}`grove` {term}`key` (see
{doc}`index`).

The snippets read `genes.bed.gz`; substitute any BED file. If you have none, save these three tab-separated
lines as `genes.bed` and use that name:

```text
chr1	100	200	geneA	0	+
chr1	300	400	geneB	0	-
chr2	50	150	geneC	0	+
```

Installation and how to compile the C++ examples: {doc}`/guide/installation`.

## Reading a BED file

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

```cpp
#include <genogrove/io/bed_reader.hpp>
#include <iostream>

namespace gio = genogrove::io;

int main() {
    gio::bed_reader reader("genes.bed.gz");

    try {
        for (const auto& entry : reader) {
            std::cout << entry.chrom << ":" << entry.start << "-" << entry.end;
            // optional fields: `if (field)` tests whether the column was present,
            // `*field` reads it, `field->member` reads one part of it
            if (entry.name)   std::cout << " " << *entry.name;      // BED4+
            if (entry.strand) std::cout << " " << *entry.strand;    // BED6+
            if (entry.blocks) std::cout << " (" << entry.blocks->count << " blocks)";   // BED12
            std::cout << "\n";
        }
    } catch (const std::runtime_error& e) {              // the exception a bad line raises
        std::cerr << "Parse error: " << e.what() << "\n";
    }
    return 0;
}
```

The constructor's signature and options (a declaration, not runnable code):

```cpp
explicit bed_reader(const std::filesystem::path& path);                              // default options
bed_reader(const std::filesystem::path& path, const bed_reader_options& options);
struct bed_reader_options {
    bool skip_invalid_lines = false;   // skip malformed lines instead of throwing
    std::string region = "";           // tabix region, see below
};
```

`region` restricts reading to one locus of an indexed `.gz` file — see {doc}`region_access`.

`reader.extra_fields()` (genogrove 0.28.0) returns the text of columns 4 and up of the record that
the last read returned, as it is in the file (tab-separated). It is a `std::string_view`, empty for
a BED3 line and valid until the next read. Use it when you want to keep the extra columns as one
text and not as parsed fields. A `std::string_view` does not own its text, so copy it into a
`std::string` when you keep it past the next read:

```cpp
gio::bed_entry entry;
while (reader.read_next(entry)) {
    std::string extra(reader.extra_fields());   // the copy stays valid after the next read
    std::cout << entry.chrom << " -> " << extra << "\n";
}
```

::::

::::{tab-item} {{ py_tab }}
:sync: py

```python
import pygenogrove as pg

try:
    for entry in pg.BedReader("genes.bed.gz"):
        line = f"{entry.chrom}:{entry.start}-{entry.end}"
        if entry.name is not None:   line += f" {entry.name}"          # BED4+
        if entry.strand is not None: line += f" {entry.strand}"        # BED6+
        if entry.blocks is not None: line += f" ({entry.blocks.count} blocks)"   # BED12
        print(line)
except RuntimeError as e:                         # the exception a bad line raises
    print("Parse error:", e)
```

The constructor's signature (not runnable code):

```python
BedReader(path: str | os.PathLike, skip_invalid_lines: bool = False, region: str = "")
```

`skip_invalid_lines=True` skips malformed lines instead of raising; `region` restricts reading to
one locus of an indexed `.gz` file — see {doc}`region_access`.

::::

:::::

## The BED record

Required fields are always present; the rest are optional and absent (`None` in Python, an empty
optional in C++) when the line did not have them.

The blocks of a BED12 line (columns 10–12) are for example the exons of a transcript. Each block has
a size and a start, and the **start is an offset from the `start` of the record**, not a genome
position. A block must lie inside the record; a block that ends exactly at the end of the record is
valid.

The reader checks the optional columns and rejects a line that breaks one of these rules (with
`skip_invalid_lines` the line is skipped):

- **Score** (column 5): an integer from 0 to 1000. A decimal score, or a larger score such as the
  ones in some narrowPeak files, is an error (`Invalid score format`, `Invalid score (must be
  0-1000)`). To read such a file, first set column 5 to an integer from 0 to 1000, or use
  `skip_invalid_lines` to drop those lines.
- **Strand** (column 6): exactly one of `+`, `-` and `.` (`Invalid strand`).
- **Thickness** (columns 7 and 8, `thickStart` and `thickEnd` in the BED format; the `thickness`
  field of the record below holds both): `thickStart` is not after `thickEnd`, and both lie inside
  the record (`Invalid thickness`).
- **Color** (column 9): `R,G,B` with each value from 0 to 255, or a single `0` (`Invalid RGB
  format`, `Invalid RGB values (must be 0-255)`). A single `0` means "no color": the field is
  absent in the record, as if the line did not have it.
- **Column groups**: columns 7 to 9 come together, and columns 10 to 12 come together. A line that
  stops inside a group is an error (`Incomplete BED9 fields`, `Incomplete BED12 fields`). A line
  with 3, 4, 5, 6, 9 or 12 columns is always complete.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

`gio::bed_entry`:

| Field | Type | Column |
|---|---|---|
| `chrom` | `std::string` | 1 |
| `start`, `end` | `size_t` (unsigned integer; 0-based half-open) | 2, 3 |
| `name` | `std::optional<std::string>` | 4 |
| `score` | `std::optional<int>` | 5 |
| `strand` | `std::optional<char>` (`'+'` / `'-'` / `'.'`) | 6 |
| `thickness` | `std::optional<thick_info>` (`start`, `end`) | 7, 8 |
| `item_rgb` | `std::optional<rgb_color>` (`red`, `green`, `blue`, 0–255) | 9 |
| `blocks` | `std::optional<block_info>` (`count`, `sizes`, `starts`) | 10–12 |

`std::optional<T>` is "a `T` that may be absent": test it like a bool, then read it with `*` (or
`->` for a member of it).

A record can also be built by hand — `bed_entry()` or `bed_entry(chrom, start, end)`, then set the
optional fields — and all fields are plain members you can read and assign.

Methods:

- `gdt::interval to_interval() const` — the grove key `[start, end - 1]`; throws
  `std::invalid_argument` (the program stops with an error) if `end <= start`, because an empty record has no closed form
- `gdt::genomic_coordinate to_coordinate() const` — the same key with the strand from column 6
  (`.` when the strand is absent); throws like `to_interval()`
- `serialize(os)`, `static deserialize(is)` — binary {term}`serialization`, so a
  `grove<gdt::interval, gio::bed_entry>` (a grove whose {term}`payload` is the whole record) can be
  saved to disk directly. The {term}`CLI`'s `idx` command stores a smaller payload of its own for
  BED input, so a CLI BED index is not a grove of `bed_entry` (see {doc}`/cli`)

Otherwise the fields are the record.

**Block limit.** One record can hold at most `gio::block_info::max_blocks` (4096) blocks
(genogrove 0.27.1 and later). The reader, `block_info::serialize()` and `block_info::deserialize()`
use the same limit, so every record that the reader accepts can be saved and loaded again:

- The reader rejects a line with more blocks (`Block count exceeds the supported maximum of 4096`),
  a block that starts outside the record (`Block start position outside interval bounds`) and a
  block that ends outside it (`Block end position outside interval bounds`). With
  `skip_invalid_lines` such a line is skipped like any other invalid line.
- `block_info::serialize()` throws `std::runtime_error` and writes nothing when `count` is
  negative, is above the limit, or is not the length of `sizes` and of `starts`. Keep the three in
  step when you build a `block_info` by hand. `deserialize()` throws for the same conditions.

::::

::::{tab-item} {{ py_tab }}
:sync: py

`BedEntry` — attributes are read/write:

| Attribute | Type | Column |
|---|---|---|
| `chrom` | `str` | 1 |
| `start`, `end` | `int` (0-based half-open) | 2, 3 |
| `name` | `Optional[str]` | 4 |
| `score` | `Optional[int]` | 5 |
| `strand` | `Optional[str]`, one of `'+'` / `'-'` / `'.'` | 6 |
| `thickness` | `Optional[ThickInfo]` (`start`, `end`) | 7, 8 |
| `item_rgb` | `Optional[RgbColor]` (`red`, `green`, `blue`, 0–255) | 9 |
| `blocks` | `Optional[BlockInfo]` (`count`, `sizes`, `starts`) | 10–12 |

`Optional[str]` means "a `str`, or `None` when the column is absent": test it with `if entry.name:`
or `is not None`. Whole records saved in a `BedGrove` go to disk with `serialize` (see
{doc}`/guide/serialization/index`).

Constructors: `BedEntry()` and `BedEntry(chrom, start, end)`; set the optional attributes
afterwards. `repr(entry)` shows the record. Assigning an empty or multi-character `strand` raises
`ValueError`, `None` clears it. List fields (`blocks.sizes`, `blocks.starts`) are returned and
assigned by copy, so `entry.blocks.sizes.append(1)` does not change the record — build a new list
and assign it.

`thickness`, `item_rgb` and `blocks` are also returned as copies (pygenogrove 0.11.0 and later).
A change to a field of the returned object does not change the record: `entry.thickness.start = 9`
has no effect. To change one of the three, assign a complete new object, or `None` to clear it:

```python
entry.thickness = pg.ThickInfo(start=120, end=180)   # replaces columns 7 and 8
entry.item_rgb = None                                # clears column 9
```

Methods:

- `to_coordinate()` — the grove key as a `GenomicCoordinate` `[start, end - 1]`, with the strand from
  column 6 (`'.'` when absent); raises `ValueError` (the script stops with an error) if `end <= start` (pygenogrove 0.10.0 and later),
  or if the strand is not one of `+`, `-`, `.` and `*` (pygenogrove 0.11.0 and later; before, such a strand became `.`).
  A record from `BedReader` always has a valid strand; this concerns a record whose `strand` your code set.
  `BedGrove.insert(index, entry)` calls it for you and stores the record as the payload (see
  {doc}`/guide/grove/loading_data`)

::::

:::::

## Loading into a grove

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

The grove, its {term}`order` (the `100`) and `insert_data` are explained in {doc}`/guide/grove/index`.
`to_interval()` converts the half-open end for you:

```cpp
#include <genogrove/io/bed_reader.hpp>
#include <genogrove/structure/grove/grove.hpp>
#include <genogrove/data_type/interval.hpp>

namespace gio = genogrove::io;
namespace gdt = genogrove::data_type;
namespace gst = genogrove::structure;

int main() {
    gst::grove<gdt::interval, std::string> g(100);   // interval keys, string payloads;
                                                     // 100 = tree order, a good default
    gio::bed_reader reader("genes.bed.gz");
    for (const auto& e : reader) {
        // payload: the name column, or "unnamed" when the line had none
        g.insert_data(e.chrom, e.to_interval(), e.name.value_or("unnamed"));
    }
    return 0;
}
```

If the file is sorted by start and then by end, add `gst::sorted` as the last argument for the
faster append path. Sorting by start alone is not enough: two records with the same start must come
in order of their end. Use this tag only when you know the file has that order. The
{term}`sorted insert` does not check, and a wrong order silently breaks the tree (see
{doc}`/guide/grove/inserting`). For large files collect per chromosome and {term}`bulk-insert <bulk insert>` — see {doc}`/guide/grove/loading_data`.

::::

::::{tab-item} {{ py_tab }}
:sync: py

`BedGrove.insert(index, entry)` derives the {term}`0-based closed` key from the record, so no
conversion is needed:

```python
import pygenogrove as pg

g = pg.BedGrove(100)                                     # 100 = tree order, a good default
for e in pg.BedReader("genes.bed.gz"):
    g.insert(e.chrom, e)

# Alternative to the loop above: bulk insert into a NEW grove, one chromosome at a time
g = pg.BedGrove(100)
g.insert_bulk("chr1", [e for e in pg.BedReader("genes.bed.gz") if e.chrom == "chr1"])
```

The C++ example stores the name column as payload; a `BedGrove` stores the whole `BedEntry`, so the
name is still there after a query, as `hit.data.name` for each hit `hit` of the result. The bulk-insert variant above shows `chr1` only, as
one chromosome of the loop.

Sortedness: `insert` finds the right place itself, so the file need not be sorted.
`insert_bulk(index, entries)` sorts the list you give it, but it only appends to the index. If the
index already holds keys, no new key may be below the largest existing key, whatever the value of
`presorted`. From pygenogrove 0.11.0 the call checks this and raises `ValueError` with the grove
unchanged, so the simplest use is `insert_bulk` on an empty index, such as the `chr1` index of a
new grove. Pass `presorted=True` only when the list is already ordered by start and then end; that
path skips the sort, and it raises `ValueError` for a list that is not in order. The single-record
fast path `insert_sorted(index, coord, data)` takes an explicit coordinate and payload, not a bare
entry. See {doc}`/guide/grove/loading_data` for the typed groves.

::::

:::::
