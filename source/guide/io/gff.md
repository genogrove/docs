# GFF3 / GTF Files

GFF3 and GTF files hold gene annotations, one feature (gene, transcript, exon, …) per line. One
reader handles both: it detects the format from the attribute column — the ninth column, written
`key=value` in GFF3 and `key "value"` in GTF. Plain and gzip/bgzip-compressed (`.gz`) files are
detected automatically. Coordinates are **1-based closed** `[start, end]`; `to_interval()` and
`to_coordinate()` subtract 1 from both ends to give a {term}`grove` {term}`key` (see {doc}`index`).

The snippets read `annotations.gtf.gz`; substitute any GFF3 or GTF file. If you have none, save these
two tab-separated lines as `annotations.gtf` and use that name:

```text
chr1	src	gene	101	200	.	+	.	gene_id "g1"; gene_name "geneA";
chr1	src	exon	101	150	.	+	.	gene_id "g1"; transcript_id "t1"; tag "basic"; tag "CCDS";
```

Installation and how to
compile the C++ examples: {doc}`/guide/installation`.

## Reading a GFF/GTF file

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

```cpp
#include <genogrove/io/gff_reader.hpp>
#include <iostream>

namespace gio = genogrove::io;

int main() {
    gio::gff_reader reader("annotations.gtf.gz");

    try {
        for (const auto& entry : reader) {
            std::cout << entry.seqid << " " << entry.type << " "
                      << entry.start << "-" << entry.end;
            // get_gene_id() returns an optional: `if (id)` tests whether a gene_id
            // was present, `*id` reads it
            if (auto id = entry.get_gene_id()) std::cout << " " << *id;
            // `cond ? a : b` picks a when cond is true, b otherwise
            std::cout << (entry.is_gtf() ? " [GTF]" : " [GFF3]") << "\n";
        }
    } catch (const std::runtime_error& e) {              // the exception a bad line raises
        std::cerr << "Parse error: " << e.what() << "\n";
    }
    return 0;
}
```

The constructor's signature and options (a declaration, not runnable code):

```cpp
explicit gff_reader(const std::filesystem::path& path);                              // default options
gff_reader(const std::filesystem::path& path, const gff_reader_options& options);
struct gff_reader_options {
    bool skip_invalid_lines = false;   // skip malformed lines instead of throwing
    bool validate_gtf = false;         // enforce mandatory GTF attributes, see "GTF validation"
    std::string region = "";           // tabix region, see below
};
```

`region` restricts reading to one locus of an indexed `.gz` file — see {doc}`region_access`.

::::

::::{tab-item} {{ py_tab }}
:sync: py

```python
import pygenogrove as pg

try:
    for entry in pg.GffReader("annotations.gtf.gz"):
        line = f"{entry.seqid} {entry.type} {entry.start}-{entry.end}"
        gene_id = entry.get_gene_id()             # None when the feature has no gene_id
        if gene_id is not None: line += f" {gene_id}"
        line += " [GTF]" if entry.is_gtf() else " [GFF3]"
        print(line)
except RuntimeError as e:                         # the exception a bad line raises
    print("Parse error:", e)
```

The constructor's signature (not runnable code):

```python
GffReader(path: str | os.PathLike, skip_invalid_lines: bool = False, validate_gtf: bool = False,
          region: str = "")
```

`skip_invalid_lines=True` skips malformed lines instead of raising; `validate_gtf=True` enforces
the mandatory GTF attributes (see [GTF validation](#gtf-validation)); `region` restricts reading to
one locus of an indexed `.gz` file — see {doc}`region_access`.

::::

:::::

## The GFF record

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

`gio::gff_entry`:

| Field | Type | Column |
|---|---|---|
| `seqid` | `std::string` | 1 |
| `source` | `std::string` | 2 |
| `type` | `std::string` (`gene`, `exon`, `CDS`, …) | 3 |
| `start`, `end` | `size_t` (unsigned integer; 1-based closed) | 4, 5 |
| `score` | `std::optional<double>` (`nullopt` for `.`) | 6 |
| `strand` | `std::optional<char>` (`'+'`, `'-'`, `'.'`, `'?'`) | 7 |
| `phase` | `std::optional<int>` (0, 1 or 2: how many bases to skip to reach the next codon; CDS only) | 8 |
| `attributes` | `gio::gff_attributes` — the names of column 9, each with one or more values; see [Attributes](#attributes) | 9 |
| `format` | `gff_format::GFF3` / `GTF` / `UNKNOWN` (named constants) | — |

`std::optional<T>` is "a `T` that may be absent": test it like a bool, then read it with `*`.

A record can also be built by hand — `gff_entry()` or `gff_entry(seqid, start, end, type)` — and
all fields are plain members you can read and assign.

Methods:

- `is_gtf()`, `is_gff3()` — the detected format
- `get_attributes(key)` and the named attribute helpers — see [Attributes](#attributes)
- `gdt::interval to_interval() const` — the grove key `[start - 1, end - 1]`. It does not check the
  record. Parsed records always have `start >= 1`. A record that your own code creates, not a reader,
  can break this rule: with `start == 0` and `end > 0` the key constructor throws
  `std::invalid_argument`, and with `end == 0` the key is a huge number that the constructor accepts
- `gdt::genomic_coordinate to_coordinate() const` — the same key with the strand from column 7 (`?`
  and no strand both become `.`; `?` means an unknown strand)
- `serialize(os)`, `static deserialize(is)` — binary {term}`serialization`, so a
  `grove<gdt::interval, gio::gff_entry>` (a grove whose {term}`payload` is the whole record) can be
  saved to disk directly. A GFF/GTF index of the {term}`CLI`'s `idx` command is a
  `grove<gdt::interval, gio::gff_entry, std::string>` (the third type is the label of a graph edge)
  behind a 12-byte file header (see {doc}`/cli`). genogrove 0.28.0 stores the attributes in a new
  form. A grove of `gff_entry` that 0.27.x saved is still readable by 0.27.x, but 0.28.0 cannot
  read it: the load fails or gives wrong records. For 0.28.0, build the grove again from the
  GFF/GTF file (see {doc}`/guide/serialization/format`)

::::

::::{tab-item} {{ py_tab }}
:sync: py

`GffEntry` — attributes are read/write:

| Attribute | Type | Column |
|---|---|---|
| `seqid` | `str` | 1 |
| `source` | `str` | 2 |
| `type` | `str` (`gene`, `exon`, `CDS`, …) | 3 |
| `start`, `end` | `int` (1-based closed) | 4, 5 |
| `score` | `Optional[float]` | 6 |
| `strand` | `Optional[str]`, one of `'+'`, `'-'`, `'.'`, `'?'` | 7 |
| `phase` | `Optional[int]` (0, 1, 2; CDS only) | 8 |
| `attributes` | `dict[str, list[str]]`, a dictionary: each attribute name gives a list of text values. You get a copy, so a change to the copy (`entry.attributes["x"] = ["y"]`) does not change the record — assign a whole dictionary, see [Attributes](#attributes) | 9 |
| `format` | `GffFormat.GFF3` / `GTF` / `UNKNOWN` | — |

`Optional[float]` means "a `float`, or `None` when the column is `.`" (the same for the other `Optional` types): test it with `is not None`.

Constructors: `GffEntry()` and `GffEntry(seqid, start, end, type)`. `repr(entry)` shows the record.

Methods:

- `is_gtf()`, `is_gff3()` — the detected format
- `get_attributes(key)` and the named attribute helpers — see [Attributes](#attributes)
- `to_coordinate()` — the grove key as a `GenomicCoordinate` `[start - 1, end - 1]`, with the strand
  from column 7 (`?` and no strand both become `'.'`); raises `ValueError` if `start < 1` or
  `end < start` (pygenogrove 0.10.0 and later). `GffGrove.insert(index, entry)` calls it for you and
  stores the record as the payload (see {doc}`/guide/grove/loading_data`)

::::

:::::

## Attributes

Column 9 is parsed into a list of names, each with one or more values. Helpers look up the common names and paper over the
GFF3/GTF naming differences. Semicolons inside quoted GTF values (`gene_name "a;b"`) are kept as
part of the value; GFF3 writes a literal semicolon inside a value as `%3B` (a percent-encoded character), as the spec requires.

In GFF3, `Parent=` names the feature that a line belongs to. An exon line has the transcript as its
parent, and a transcript line has the gene. A line can list several parents, separated by commas
(`Parent=t1,t2`).

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

| Helper | Returns | Looks up |
|---|---|---|
| `get_gene_id()` | `std::optional<std::string>` | `gene_id`; in GFF3, the `ID` of a `gene` feature, or the single `Parent` of an `mRNA`, `transcript`, `lnc_RNA`, `ncRNA`, `rRNA` or `tRNA` feature |
| `get_transcript_id()` | `std::optional<std::string>` | `transcript_id`; in GFF3, the single `Parent` of an `exon`, `CDS`, `five_prime_UTR`, `three_prime_UTR` or `UTR` feature (empty when there are several parents) |
| `get_parent_ids()` | `std::vector<std::string>` | the GFF3 `Parent` attribute, split at commas; empty when absent |
| `get_exon_number()` | `std::optional<int>` | `exon_number` |
| `get_gene_name()` | `std::optional<std::string>` | `gene_name`, then GFF3 `Name` |
| `get_gene_biotype()` | `std::optional<std::string>` | `gene_biotype`, `gene_type`, `biotype` |
| `get_attributes(key)` | `std::vector<std::string>` | every value of the name `key`, in file order; empty when the name is absent (`key` may be any string type) |

**A name can have several values.** A GTF line can repeat a name (`tag "basic"; tag "CCDS";`), and
every value is kept in file order. The helpers that return one value (`get_gene_id()`,
`get_gene_name()`, ...) read the **first** value of a repeated name. `get_parent_ids()` collects
every `Parent` entry and splits each value at commas. Other GFF3 values with commas stay one value.

`entry.attributes` is a `gio::gff_attributes` (genogrove 0.28.0; before, a `std::map`). With `entry`
from the reading loop above:

```cpp
// first() returns an optional view of the first value: empty when the name is absent.
// A std::string_view is a read-only look at text that the attributes own; it does not copy.
// `if (init; cond)` runs the lookup and the test in one statement.
if (auto id = entry.attributes.first("ID"); id) {
    std::cout << *id << "\n";
}

// every value of every name, sorted by name
entry.attributes.for_each([](std::string_view name, std::string_view value) {
    std::cout << name << " = " << value << "\n";
});
```

Methods of `gff_attributes`:

- `first(name)` → `std::optional<std::string_view>` — the first value of the name
- `values(name)` → `std::vector<std::string>` — every value in the order added; empty when the name
  is absent
- `at(name)` → `std::vector<std::string>` — like `values`, but throws `std::out_of_range` when the
  name is absent
- `contains(name)`, `empty()`, `size()` (the number of names; a name with several values counts
  once)
- `add(name, value)` — add one value after the values that the name already has
- `set(name, values)` — replace the values of the name; an empty list removes the name
- `erase(name)`, `clear()`
- `for_each(fn)` — call `fn(name, value)` for each value, sorted by name;
  `for_each(name, fn)` — call `fn(value)` for each value of one name
- `==` — two sets are equal when they have the same names with the same values in the same order;
  the order of the names in the file does not matter

The views from `first` and `for_each` are valid until the attributes change. A name or a value
must not contain a `\0` character: `add` and `set` throw `std::runtime_error`, and the reader
treats a line with a `\0` in column 9 as an invalid line.

Code written for genogrove 0.27.x changes like this: `attributes["x"] = {"a"}` becomes
`attributes.set("x", {"a"})`, `attributes.find(name)` becomes `attributes.first(name)` or
`attributes.values(name)`, and a range-`for` loop over the map becomes `for_each`.
`get_attribute(key)` was removed in 0.27.1; use `get_attributes(key)`.

::::

::::{tab-item} {{ py_tab }}
:sync: py

| Helper | Returns | Looks up |
|---|---|---|
| `get_gene_id()` | `Optional[str]` | `gene_id`; in GFF3, the `ID` of a `gene` feature, or the single `Parent` of an `mRNA`, `transcript`, `lnc_RNA`, `ncRNA`, `rRNA` or `tRNA` feature |
| `get_transcript_id()` | `Optional[str]` | `transcript_id`; in GFF3, the single `Parent` of an `exon`, `CDS`, `five_prime_UTR`, `three_prime_UTR` or `UTR` feature (`None` when there are several parents) |
| `get_parent_ids()` | `list[str]` | the GFF3 `Parent` attribute, split at commas; empty when absent |
| `get_exon_number()` | `Optional[int]` | `exon_number` |
| `get_gene_name()` | `Optional[str]` | `gene_name`, then GFF3 `Name` |
| `get_gene_biotype()` | `Optional[str]` | `gene_biotype`, `gene_type`, `biotype` |
| `get_attributes(key)` | `list[str]` | every value of the name `key`, in file order; `[]` when the name is absent |

**A name can have several values** (pygenogrove 0.10.1 and later; see
[Checking your version](../installation.md#checking-your-version)). A GTF line can repeat a name
(`tag "basic"; tag "CCDS";`), and every value is kept in file order. The helpers that return one
value (`get_gene_id()`, `get_gene_name()`, ...) read the **first** value of a repeated name.
`get_parent_ids()` collects every `Parent` entry and splits each value at commas. Other GFF3 values
with commas stay one value.

One exception: when a GFF3 line has no `transcript_id` (or `gene_id`) and more than one parent
(`Parent=t1,t2` or `Parent=t1;Parent=t2`), `get_transcript_id()` (or `get_gene_id()`) returns
`None`, not the first parent. Use `get_parent_ids()` for such a line.

`entry.attributes` is a `dict[str, list[str]]`. This script runs on the sample file from the top of
the page:

```python
import pygenogrove as pg

for entry in pg.GffReader("annotations.gtf"):
    tags = entry.get_attributes("tag")           # [] when the line has no tag
    gene_ids = entry.attributes.get("gene_id")   # entry.attributes is a copy; None when absent
    print(entry.type, tags, gene_ids)

    # To change an attribute, change the copy and assign the whole dictionary back.
    # Each value is a list. This changes the record in memory, not the file.
    attrs = entry.attributes
    attrs["note"] = ["checked"]
    entry.attributes = attrs
    print(entry.get_attributes("note"))
```

```text
gene [] ['g1']
['checked']
exon ['basic', 'CCDS'] ['g1']
['checked']
```

A record that a reader returns has one value or more for each name. From pygenogrove 0.11.0 two
rules apply when your own code assigns `entry.attributes`:

- A name with an empty list (`{"note": []}`) is not stored: the name is absent from the record
  immediately after the assignment. (In 0.10.1 the name stayed until `serialize`.)
- A name or a value must not contain a NUL character (`"\0"`): the assignment raises `ValueError`.
  `GffReader` treats a line with a NUL character in column 9 as an invalid line.

Code written for pygenogrove 0.10.0 changes like this:

- `entry.get_attribute(key)` was removed, so the old call raises `AttributeError`. Use
  `entry.get_attributes(key)`, which returns a list and not `Optional[str]`.
- A value from `entry.attributes[key]` is a list and not a `str`.
- Assign lists: `entry.attributes = {"gene_id": ["G1"]}` (this replaces all attributes of the
  record).
- The single-value helpers returned the last value of a repeated name before and return the first
  now. For a GFF3 line with a repeated `Parent` attribute (`Parent=t1;Parent=t2`) and no
  `transcript_id`, `get_transcript_id()` returned the last parent before and returns `None` now
  (the same for `get_gene_id()`).

::::

:::::

## GTF validation

Mandatory GTF attributes (the required attributes of the GTF 2 format) are checked only on request: with `validate_gtf` enabled,
`gene_id` is required on every feature (every line) and `transcript_id` on `exon`, `CDS`,
`start_codon`, `stop_codon`, `UTR`, `5UTR` and `3UTR` (the 5' and 3' untranslated regions). A failing record throws, or is skipped under
`skip_invalid_lines`. GFF3 files are unaffected.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

Fragments continuing the first program (`gio` alias, inside `main()`); `{.field = value}` sets
named options and leaves the rest at their defaults:

```cpp
gio::gff_reader strict("annotations.gtf.gz", gio::gff_reader_options{.validate_gtf = true});
gio::gff_reader lenient("annotations.gtf.gz",
    gio::gff_reader_options{.skip_invalid_lines = true, .validate_gtf = true});

for (const auto& entry : lenient) {           // only records passing validation arrive here
    std::cout << entry.type << "\n";
}
```

::::

::::{tab-item} {{ py_tab }}
:sync: py

```python
import pygenogrove as pg

strict  = pg.GffReader("annotations.gtf.gz", validate_gtf=True)
lenient = pg.GffReader("annotations.gtf.gz", skip_invalid_lines=True, validate_gtf=True)

for entry in lenient:                         # only records passing validation arrive here
    print(entry.type)
```

::::

:::::

## Loading into a grove

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

```cpp
#include <genogrove/io/gff_reader.hpp>
#include <genogrove/structure/grove/grove.hpp>
#include <genogrove/data_type/interval.hpp>

namespace gio = genogrove::io;
namespace gdt = genogrove::data_type;
namespace gst = genogrove::structure;

int main() {
    gst::grove<gdt::interval, std::string> g(100);   // payload: the gene ID;
                                                     // 100 = tree order, a good default
    gio::gff_reader reader("annotations.gtf.gz");
    for (const auto& e : reader) {
        auto gene_id = e.get_gene_id();
        if (e.type != "gene" || !gene_id) continue;  // skip anything but genes with an ID
        g.insert_data(e.seqid, e.to_interval(), *gene_id);   // *: the ID
    }
    return 0;
}
```

GFF files are often but not always position-sorted. Add `gst::sorted` ({term}`sorted insert`) as
the last argument only when you know the file is sorted by start and then by end. Sorting by start
alone is not enough, because two records with the same start must come in order of their end. That
path does not check, and a wrong order silently breaks the tree (see
{doc}`/guide/grove/inserting`).

::::

::::{tab-item} {{ py_tab }}
:sync: py

`GffGrove.insert(index, entry)` derives the {term}`0-based closed` key from the 1-based record:

```python
import pygenogrove as pg

g = pg.GffGrove(100)                                     # 100 = tree order, a good default
for e in pg.GffReader("annotations.gtf.gz"):
    if e.type == "gene":
        g.insert(e.seqid, e)
```

Every gene is inserted, with or without a `gene_id`: here the payload is the whole `GffEntry`, so a
missing ID costs nothing, whereas in the C++ example the ID *is* the payload and records without one
are skipped.

Sortedness: `insert` finds the right place itself, so the file need not be sorted.
`insert_bulk(index, entries)` sorts the list you give it, but it only appends to the index. If the
index already holds keys, no new key may be below the largest existing key, whatever the value of
`presorted`. From pygenogrove 0.11.0 the call checks this and raises `ValueError` with the grove
unchanged, so the simplest use is `insert_bulk` on an empty index. Pass
`presorted=True` only when the list is already ordered by start and then end; a list that is not
in order raises `ValueError`. See
{doc}`/guide/grove/loading_data` for the typed groves.

::::

:::::
