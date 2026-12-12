# CLI

The genogrove command-line interface provides tools for indexing and querying genomic interval files.

It has three commands: [`idx`](#idx-index) builds an index, [`isec`](#isec-intersect) finds
overlaps, and [`match`](#match-compare-chains) compares chains of intervals with the chains in an
index. A {term}`chain` is an ordered list of intervals that belong together, for example the exons
of a transcript or the aligned blocks of a read.

The CLI is not built by default. Build it from a checkout of genogrove (see
{doc}`/guide/installation` for the prerequisites):

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_CLI=ON
cmake --build build
./build/bin/genogrove --version
```

The examples on this page write `genogrove` for `./build/bin/genogrove`.

## Global options

- `-v, --version`: Print the genogrove version (`genogrove <major>.<minor>.<patch>`) and exit with status 0 (no error).
- `-h, --help`: Print the list of commands and exit with status 0. After a command (`genogrove isec --help`)
  it prints the options of that command.

```bash
genogrove --version
# genogrove 0.28.0
```

**Invalid arguments** — an unrecognized flag, a non-integer value for an integer option (e.g. `-k foo`),
or a missing option argument reports the error on stderr and exits with status 1:

```bash
genogrove idx -k foo input.bed
# Argument 'foo' failed to parse
# exit status: 1
```

## Commands

### idx (Index)

Builds an index from a BED or GFF/GTF file and writes it to a zlib-compressed `.gg` index file.
The index can later be searched directly with `isec -i` and `match -i`, avoiding a re-parse of the
source file.

The input file type is detected automatically and determines what the index holds:

- BED → one key per line, stored with `.gg` payload_type `0x05` (BED). See
  [What a BED index stores](#what-a-bed-index-stores).
- GFF3/GTF → a linked gene model, stored with `.gg` payload_type `0x04` (GFF). See
  [GFF/GTF index: the linked gene model](#gff-gtf-index-the-linked-gene-model).
- anything else → error `unsupported input format (only BED, GFF, and GTF are supported)`

**Usage:**

```bash
genogrove idx [OPTIONS] <inputfile>
```

**Options:**

- `-o, --outputfile <file>`: Output index file (default: `<inputfile>.gg`, written next to the input)
- `-k, --order <int>`: B+ tree order (default: 64, minimum: 3)
- `-s, --sorted`: Build with less memory, a little slower. The input must be sorted by start within each chromosome (BED only — see [Build mode and `-s`](#build-mode-and-s))
- `-l, --links <file>`: Attach directed graph edges from a TSV (BED or GFF/GTF input — see [Links](#links-attaching-graph-edges) below)
- `-t, --timed`: Print the indexing time

**Examples:**

```bash
# Build target.bed.gg next to the input file
genogrove idx target.bed

# Write the index to a specific path
genogrove idx target.bed -o /data/target.gg

# Sorted input, built with less memory, with timing
genogrove idx -s -t sorted.bed

# Index a GFF/GTF file
genogrove idx annotation.gff3 -o annotation.gg

# Attach graph edges from a links TSV (BED input)
genogrove idx features.bed -l links.tsv -o features.gg

# Attach graph edges to a GFF/GTF index (the links file names a tag for each name)
genogrove idx genes.gtf -l links.tsv -o genes.gg
```

```{note}
The `.gg` header records a `payload_type` byte that distinguishes index types (`0x05` BED,
`0x04` GFF). `isec` and `match` use this byte to read the index. See the
{doc}`format page </guide/serialization/format>` for the full header layout.
```

```{warning}
**An index written by genogrove 0.27.x or earlier cannot be read by 0.28.0.** Both payloads
changed, so `isec` and `match` stop with `this .gg file is an index of an older layout ...; please
re-create the index`. Run `genogrove idx` again on the source file.
```

(build-mode-and-s)=
#### Build mode and `-s`

By default `idx` collects the records of each chromosome, sorts them and builds each tree in one
step. The input file does not need to be sorted.

With `-s` / `--sorted`, `idx` appends each BED record directly. This needs less memory and is a
little slower. The records of each chromosome must then be sorted by start. `idx` checks the order
while it reads: a record that starts before the record before it on the same chromosome stops the
command with exit status 1, and no index is written:

```text
Error: the input is not sorted by start (-s/--sorted): chr1	250	260 comes after start 300; sort the file or run without -s
```

Only the start is compared, so a file sorted by start only (for example from `bedtools sort`) is
accepted. Equal intervals are accepted, and a chromosome can come back later in the file.

For GFF/GTF input `-s` has no effect: `idx` sorts the records itself and prints a note on stderr.

(output-file)=
#### Output file

`idx` builds the index fully in memory before it opens the output, and then writes to a temporary
file next to the destination (`<output>.tmp-<8 hex digits>`). The temporary file replaces the
destination only after the write succeeded. So:

- A parse error, a malformed links file or a failed write leaves an existing `.gg` at the output
  path as it was. A killed process can leave the temporary file behind.
- The directory of the output must be writable.
- A replaced file keeps its permission bits when the system allows the copy (a failed copy is not
  an error). It is a new file, so its owner, ACLs and other hard links are not carried over. If
  the output is a symlink to a file that exists, the file it points to is replaced and the link
  stays. A symlink whose target does not exist is replaced by the new file.
- An output that exists and is not a regular file, for example `/dev/null` or a named pipe, is
  written directly: there is no temporary file and no rename.
- **The output must not be an input.** If the output (also the default `<inputfile>.gg`) is the
  same file as the input or the links file — the same path, a symlink or a hard link — `idx` stops
  with `Error: output file <path> is the same file as the <input file|links file> (<path>); choose
  a different output path`.
- A failed write reports `Error: failed to write output file: <path>`.

The same rules hold for `isec -o` and `match -o`.

(what-a-bed-index-stores)=
#### What a BED index stores

Each BED record is one key. The key interval holds `start` and `end`; the payload holds the number
of the chromosome name and columns 4 and up as one text, as they are in the file. The chromosome
names are stored one time, between the file header and the grove.

This payload is a type of the CLI, not `gio::bed_entry`. A library program therefore cannot load a
CLI BED index with `grove<interval, gio::bed_entry>`; use `isec` and `match` to query it, or build
your own grove from the BED file (see {doc}`guide/grove/loading_data`).

(gff-gtf-index-the-linked-gene-model)=
#### GFF/GTF index: the linked gene model

For GFF/GTF input `idx` does not store one key per line. It builds a linked model of the genes:

| Line type | Stored as |
|---|---|
| `gene`, `transcript`, any other type | one key per line |
| `exon` | one key per distinct (chromosome, start, end, strand), shared by the transcripts that use it |
| `CDS`, UTR, start/stop codon | list entries on the transcript record: an attribute named like the type, with the values `start-end` (`CDS`: `start-end:phase`), in file coordinates. A transcript record with no `protein_id` gets the first `protein_id` value on its `CDS` lines |

Every key is in the tree, so `isec` finds genes, transcripts and exons by position. Graph edges
connect the records (the edge text is fixed):

| Edge | Text |
|---|---|
| gene → transcript | `transcript` |
| transcript → its 5′ exon | `first:<transcript id>` |
| exon → next exon, in 5′ → 3′ order | `next:<transcript id>[,<transcript id>...]` — one edge per pair of exons, with the ids of all transcripts that use it |

The exons of a transcript are a **chain**: the `first:` edge starts it and names it, and the `next:`
edges that list its id continue it. [`isec --chain`](#printing-chains) and
[`match`](#match-compare-chains) read these chains.

**Example.** One gene `G1` with two transcripts. `T1` has the exons `E1`, `E2`, `E3`; `T2` has `E1`
and `E2`:

```text
G1 ──transcript──▶ T1 ──first:T1──▶ E1 ──next:T1,T2──▶ E2 ──next:T1──▶ E3
G1 ──transcript──▶ T2 ──first:T2──▶ E1
```

The index has six keys (`G1`, `T1`, `T2`, `E1`, `E2`, `E3`), although the file has eight gene,
transcript and exon lines: `E1` and `E2` are each stored one time.

This is `genes.gtf`, the file of the example. The GFF/GTF examples on this page use it. The columns
are separated by TAB characters; if you copy the text, replace the spaces between the columns with
tabs (the attributes in column 9 keep their spaces):

```text
chr1  x  gene        101  900  .  +  .  gene_id "G1"; gene_name "ABC";
chr1  x  transcript  101  900  .  +  .  gene_id "G1"; transcript_id "T1";
chr1  x  exon        101  200  .  +  .  gene_id "G1"; transcript_id "T1"; exon_id "E1";
chr1  x  exon        301  400  .  +  .  gene_id "G1"; transcript_id "T1"; exon_id "E2";
chr1  x  exon        801  900  .  +  .  gene_id "G1"; transcript_id "T1"; exon_id "E3";
chr1  x  transcript  101  400  .  +  .  gene_id "G1"; transcript_id "T2";
chr1  x  exon        101  200  .  +  .  gene_id "G1"; transcript_id "T2"; exon_id "E1";
chr1  x  exon        301  400  .  +  .  gene_id "G1"; transcript_id "T2"; exon_id "E2";
```

The query file `regions.bed` has three regions (BED, 0-based, half-open): one in exon `E1`, one in
the intron between `E2` and `E3`, and one on a chromosome that the index does not have:

```text
chr1  149  160  q1
chr1  500  600  q2
chr2  5    9    q3
```

```bash
genogrove idx genes.gtf -o genes.gg
# Index written to genes.gg
```

**Supported input.** The file must have the layout of a GENCODE GTF or GFF3:

- a `gene` line for every gene and a `transcript` line for every transcript (the type must be
  `transcript`; a GFF3 file that uses `mRNA` is not supported yet);
- exactly one transcript for each `exon`, `CDS`, UTR or codon line (GTF `transcript_id`, GFF3
  `Parent`).

The lines may come in any order. Any other layout stops with an error that ends with `For now idx
reads only GFF/GTF files with a line for every gene and every transcript (the layout of a GENCODE
file)`: a transcript with no `transcript` line, a transcript with no `gene` line, a line that names
no transcript or more than one, a `gene` or `transcript` line with no id.

Other errors:

- the same id on two `gene` lines or on two `transcript` lines;
- a transcript whose lines are on different chromosomes or strands;
- a transcript on another chromosome than its gene;
- a transcript id that contains a comma (the comma separates the ids on a `next:` edge);
- a `transcript` line with an attribute that has the name of a line type that the transcript has
  (`CDS`, UTR, codon), because that name is used for the list of those lines (`transcript '<id>'
  already has an attribute named '<type>'`). A `CDS` attribute on a transcript with no `CDS` line
  is accepted;
- a line in GFF3 syntax in a GTF file, or the reverse.

**The record of a shared exon** keeps the attributes on which all its lines agree. `transcript_id`
and `Parent` are dropped, because the edges hold that information. Every `exon_id` is kept (sorted),
so one exon can have several ids. An exon with no `exon_id` gets the id `<chromosome>:<start>-<end>:<strand>`.

**The same model is built for a GFF/GTF target** given to `isec -t`, so the layout rules above hold
there too.

#### Links: attaching graph edges

`idx -l/--links FILE` attaches directed edges to the grove's `graph_overlay` from a TSV file.
The edges are part of grove serialization, so a later `isec -i` against the resulting `.gg`
sees them with no extra work; [`isec --hops`](#following-graph-edges) follows them from each
overlap. After writing the index, `idx` reports how many edges it attached
(`Added N graph edges`).

**Links file format for a BED index** — a 2- or 3-column TSV:

- Comment lines (starting with `#`) and blank lines are skipped.
- Each row `nameA<TAB>nameB` adds a directed edge `nameA → nameB`.
- An optional 3rd tab-separated field attaches a text to that edge — a raw string
  (`nameA<TAB>nameB<TAB>supports_isoform=ENST00001`), stored verbatim with no quoting or escaping.
- Names are matched against BED column 4 (the `name` field). A record with an empty column 4 has no
  name.
- A row that is not exactly 2 or 3 tab-separated columns, or that has any empty column (including a
  present-but-empty 3rd), is an error naming the line number.

**Links file format for a GFF/GTF index** — the same, with one **tag column** in front:

```text
tagA:tagB<TAB>nameA<TAB>nameB[<TAB>text]
```

`tagA` is the attribute that holds `nameA`, and `tagB` the attribute that holds `nameB`. The
columns below are shown with spaces; in the file each gap is one TAB character:

```text
gene_id:gene_id          ENSG00000290825.2   ENSG00000279214.1   regulates
transcript_id:exon_id    ENST00000832824.1   ENSE00004248728.1
exon_id:gene_id          ENSE00001758273.2   ENSG00000293271.2   binds
```

| Tag | Looks at |
|---|---|
| `gene_id` | genes only |
| `transcript_id` | transcripts only |
| `exon_id` | exons only; every id of a shared exon names it |
| any other tag (`ID`, `Name`, ...) | every record that has the attribute |

A name must be on **exactly one** record. Things you will meet:

- A tag such as `gene_name` is on the gene line and also on its transcript and exon lines, so it
  names more than one record in a GENCODE file. Use `gene_id`, `transcript_id` or `exon_id`.
- For an exon use `exon_id`.
- `gene_id` and `transcript_id` do not find a record of another type that carries them (for example
  a `Selenocysteine` line).

**Constraints:**

- BED: names must be unique within the file; a duplicate column-4 name aborts indexing (`duplicate
  BED name '<name>' (names must be unique to use --links)`).
- Every linked name must resolve to a record; an unresolved name aborts, naming the missing name.
- GFF/GTF: an error gives the line of the links file — a malformed row, a tag that no record has,
  a name that no record has, a name that more than one record has.
- GFF/GTF: the text of a link must not be `transcript` and must not start with `first:` or `next:`.
  These texts mark the edges of the gene model.
- Exact-duplicate rows are de-duplicated (`graph_overlay::add_edge` does not deduplicate — see the
  graph edges guide). The dedup key includes the text, so the same `(source, target)` pair with
  two *different* texts yields two parallel edges.

On any error no index is written.

**Example** — a BED6 with named features, `features.bed` (in this file and in the links files
below, each gap between two columns is one TAB character):

```text
chr1    100    200    geneA    0    +
chr1    300    400    geneB    0    +
chr1    500    600    geneC    0    +
```

and a links TSV (`links.tsv`):

```text
# regulatory edges
geneA    geneB
geneB    geneC
```

build an index whose graph edges are visible to `isec`:

```bash
genogrove idx features.bed -l links.tsv -o features.gg
# Index written to features.gg
# Added 2 graph edges

# The edges geneA → geneB and geneB → geneC travel with the .gg
genogrove isec -q regions.bed -i features.gg

# ... and can be followed from each overlap
genogrove isec -q regions.bed -i features.gg --hops all
```

**Chains in a BED index.** A BED links file can define chains with the same texts that `idx` uses
for a GFF/GTF index: a row with the text `first:<id>` from the start record to the first member,
then rows with the text `next:<id>` from each member to the next one:

```text
# features.bed: txA and its three blocks a1, a2, a3
txA    a1    first:txA
a1     a2    next:txA
a2     a3    next:txA
```

`idx` does not check such a chain. Give each chain a unique id with no comma, and put its members
in coordinate order on one chromosome.

### isec (Intersect)

Finds overlapping intervals between a query file and a target. The target can be built on the fly
from a BED or GFF/GTF file (`-t`) or loaded from a prebuilt `.gg` index (`-i`).

`isec` dispatches on type: with `-i <prebuilt.gg>` the `.gg` header's `payload_type` byte tells it
which index type to read; with `-t <target>` the file-type detector picks the path.

**Usage:**

```bash
genogrove isec -q <queryfile> (-t <targetfile> | -i <indexfile>) [OPTIONS]
```

The query file and the target file can also be given without their flags, in this order:
`genogrove isec regions.bed genes.gtf` is the same as `genogrove isec -q regions.bed -t genes.gtf`.
With an index, give only the query file: `genogrove isec regions.bed -i genes.gg`.

**Options:**

- `-q, --queryfile <file>`: Query BED, GFF/GTF, or VCF/BCF file (required). VCF/BCF is query-only — see [VCF/BCF queries](#vcf-bcf-queries)
- `-t, --targetfile <file>`: Target BED or GFF/GTF file to build the grove from (exactly one of `-t` / `-i` required)
- `-i, --indexfile <file>`: Prebuilt `.gg` index to search against (exactly one of `-t` / `-i` required)
- `--in-place`: Query the prebuilt index (`-i`) on disk, reading only the blocks each query touches instead of loading the whole file into memory (requires `-i`)
- `-o, --outputfile <file>`: Output destination (default: stdout). The exact name `stdout` always means standard output; to write a file with this name, give a path such as `./stdout`. See [Output file](#output-file) for how a file is written
- `-k, --order <int>`: B+ tree order of the tree built from `-t` (default: 64, minimum: 3; not allowed with `-i`)
- `--hops <N|all>`: Follow the graph edges of the index from each overlapping interval up to `N` hops, or `all` for the whole connected component (default: `0` = off; requires `-i`) — see [Following graph edges](#following-graph-edges)
- `--direction out|in|both`: Which edges `--hops` follows (default: `both`)
- `--chain`: After each overlapping interval that starts a chain, print every member of the chain — see [Printing chains](#printing-chains)
- `-u, --unique`: Print each query that overlaps an interval one time — see [Reporting queries](#reporting-queries-unique-invert-count)
- `--invert`: Print each query that overlaps no interval
- `-c, --count`: Print each query one time with the number of intervals that it overlaps

Exactly one of `-t` / `-i` is required. Passing both is an error:
`-t and -i are mutually exclusive; pass a target to build from or a prebuilt index to query`.
`-k` applies only to the grove built from `-t`; passing it together with `-i` is an error
(`-k/--order only applies when building from a target (-t); a prebuilt index (-i) keeps the order
it was built with`).

(output-rows)=
#### Output rows

The output format follows the **target/index** type:

- **BED target or index** — one row per overlapping interval: `chrom`, `start`, `end` (0-based,
  half-open, as in the BED file).
- **GFF/GTF target or index** — one row per overlapping record, with six columns: `chrom`, `start`,
  `end` (as in the file: 1-based, inclusive), `type`, `id`, `strand`.

The `id` of a GFF/GTF row is:

- for an exon: its `exon_id`; several ids of a shared exon are joined with `,`;
- in a GFF3 file, for any other record: its `ID`;
- in a GTF file: the `gene_id` of a gene, the `transcript_id` of a transcript;
- `.` when the record has no id of its own (for example a GTF `Selenocysteine` line).

**Exon rows.** An exon that overlaps the query is printed after each overlapping transcript that
uses it, in 5′ → 3′ order. A shared exon can thus appear more than once for one query. An exon
whose transcript does not overlap the query comes at the end of the rows of that query.

With `genes.gg` and `regions.bed` from the
[example](#gff-gtf-index-the-linked-gene-model): the first five rows are for `q1`, which lies in
exon `E1`. The last two rows are for `q2`, which lies in an intron of `T1`. `q3` has no row.

```bash
genogrove isec -q regions.bed -i genes.gg
# chr1	101	400	transcript	T2	+
# chr1	101	200	exon	E1	+
# chr1	101	900	gene	G1	+
# chr1	101	900	transcript	T1	+
# chr1	101	200	exon	E1	+
# chr1	101	900	gene	G1	+
# chr1	101	900	transcript	T1	+
```

#### Cross-type queries

The query file type and the target/index type are **independent** — all four BED/GFF combinations
work. The query type only selects how query records are iterated; the output format follows the
**target/index** type:

| Query | Target / Index | Output |
|---|---|---|
| BED | BED | BED rows |
| BED | GFF | GFF rows |
| GFF | BED | BED rows |
| GFF | GFF | GFF rows |
| VCF/BCF | BED | BED rows |
| VCF/BCF | GFF | GFF rows |

(VCF/BCF is query-only — see [VCF/BCF queries](#vcf-bcf-queries) below.)

To make cross-type overlaps correct, both readers map to a common **0-based-inclusive** interval
space internally: BED `[start, end)` → `interval(start, end-1)`; GFF/GTF `[start, end]` (1-based) →
`interval(start-1, end-1)`. The printed output coordinates are unchanged — each hit is emitted with
the coordinates of the target file.

(vcf-bcf-queries)=
#### VCF/BCF queries

VCF and BCF files are accepted as `-q` query input, alongside BED and GFF/GTF. Both `.vcf` and
`.bcf` (binary) are recognized by extension, so BCF queries work without renaming. A VCF/BCF query
can run against any target/index — a BED or GFF `-t` file, or a `-i` index (eager or `--in-place`) —
and the output format follows the **target/index** type, exactly as for the other query
types.

VCF/BCF is **query-only**: it is never a target or an index payload. Passing a VCF/BCF file to `-t`
fails with `unsupported target format (only BED, GFF, and GTF are supported)`.

Each VCF/BCF record maps into the same canonical **0-based-inclusive** interval space as BED:
`interval(POS-1, POS-1 + len(REF) - 1)` — i.e. `end = POS-1 + len(REF)`, then `interval(start,
end-1)`. A SNP (`len(REF) == 1`) becomes a single-base interval; a multi-base REF spans `len(REF)`
bases.

```{warning}
Structural / symbolic variants (`<DEL>`, `<INS>`, breakends) carry their span in `INFO/END`, which
is **not** currently honored. Such records map positionally by `len(REF)` (single-base only when
`len(REF) == 1`), so overlap for them is positional-only.
```

```bash
# VCF query against a BED target — output is BED rows
genogrove isec -q variants.vcf -t genes.bed

# Binary BCF query against a prebuilt GFF index, read in place
genogrove isec -q variants.bcf -i genes.gg --in-place
```

#### In-place querying

By default `isec -i` deserializes the whole `.gg` into memory. `--in-place` instead queries the
index on disk via a partial reader ([`grove_view`](guide/serialization/partial_reading.md)),
loading only the blocks each query walks. Output is identical to the eager path — it is a
memory/latency trade-off:

- `--in-place` **requires `-i`**. Using it with a `-t` target (built in memory, no on-disk index)
  errors: `--in-place requires a prebuilt index (-i)`.
- It wins for targeted queries and is the only option when the index is larger than RAM. For a
  dense whole-genome query file the (non-evicting) block cache ends up loading most blocks anyway,
  so it is roughly at parity with the eager path there.

```bash
genogrove isec -q query.bed -i index.gg              # eager (default)
genogrove isec -q query.bed -i index.gg --in-place   # partial read
```

(reporting-queries-unique-invert-count)=
#### Reporting queries: `--unique`, `--invert`, `--count`

These three options print **queries**, not the intervals of the target. Each row starts with the
`chrom`, `start` and `end` of the query (0-based, half-open) for every query type; the other
columns of the query line are not printed.

| Option | Prints | Like |
|---|---|---|
| `-u`, `--unique` | each query that overlaps one interval or more, one time | `bedtools intersect -u` |
| `--invert` | each query that overlaps no interval, one time | `bedtools intersect -v` |
| `-c`, `--count` | each query one time, with the number of intervals that it overlaps as column 4 (0 for no hit) | `bedtools intersect -c` |

```bash
# Reads that hit a gene, each one time
genogrove isec -q reads.bed -i genes.gg -u

# Reads that hit no annotated record
genogrove isec -q reads.bed -i genes.gg --invert

# Number of records under each region
genogrove isec -q regions.bed -i genes.gg -c
# chr1	149	160	4
# chr1	500	600	2
# chr2	5	9	0
```

- All three work with `-t`, `-i` and `--in-place`, on BED and GFF/GTF targets.
- A query on a chromosome that the target does not have is printed by `--invert`, and gets the
  count 0 with `--count`.
- `--invert` has no short letter: `-v` is the version.
- **Count on a GFF/GTF index:** the count is the number of stored intervals (each gene, transcript
  and exon is one). An exon that transcripts share counts **one time**, while the default output
  prints it one time for each transcript, and `bedtools intersect -c` on the GFF file counts each
  line. On a BED index the three numbers are equal.
- Only one of the three is allowed (`only one of --unique, --invert and --count is allowed`), and
  none of them is allowed with `--hops` or `--chain` (`--unique is not allowed with --hops or
  --chain`).

`--unique` and `--invert` stop the search at the first hit, so they are faster than the default
output when you only need yes or no.

(following-graph-edges)=
#### Following graph edges

`--hops` makes `isec` follow the graph edges of the index from every overlapping interval (the
*seeds*) and report the intervals it reaches. It follows every edge between keys:

- the links added with [`idx --links`](#links-attaching-graph-edges);
- in a GFF/GTF index, also the edges of the
  [gene model](#gff-gtf-index-the-linked-gene-model) (gene → transcript → first exon → next exon).

The options:

- `--hops 0` (default) — plain overlap output, unchanged.
- `--hops N` — follow up to `N` edges from each seed.
- `--hops all` — no hop limit: report every interval reachable under the selected direction
  (with `--direction both`, the seed's whole connected component).
- `--direction out|in|both` — follow outgoing edges, incoming edges, or both (default `both`).

The walk is a breadth-first search from all seeds of one query at once. Deduplication is **per
query**: an interval reached from several seeds is printed **once**, with its **minimum** hop
count, under the seed that reached it first (ties go to the earlier seed), and is omitted under the
other seeds. Seeds are hop 0 and are never listed as reached.

`--hops` gives neighbours, not chains. At an exon that several transcripts share, the walk goes on
to the next exon of each of them, and with `--direction both` also back to each transcript and gene
that uses the exon. `--hops all` can therefore join genes that share one exon. To print the exons
of a transcript in order, use [`--chain`](#printing-chains).

**Output.** Each overlap row is followed by one row per interval that was attributed to that seed:

```text
<query chrom> <query start> <query end> <TAB> <seed row> <TAB> <reached row> <TAB> <hops>
```

The query columns are 0-based half-open; `<seed row>` and `<reached row>` are target rows in the
usual [output format](#output-rows).

```bash
# Build an index with edges, then report everything within two hops of each overlap
genogrove idx features.bed -l links.tsv -o features.gg
genogrove isec -q regions.bed -i features.gg --hops 2

# Only follow edges into the overlapping features
genogrove isec -q regions.bed -i features.gg --hops all --direction in
```

**Errors and warnings:**

- `--hops` with `-t` is an error (`--hops requires a prebuilt index (-i)`).
- `--hops` on an eager `-i` index with no edge at all — a BED index built without `--links` — is an
  error (`--hops has no edge to follow in <index> (build the index with 'idx --links', or from a
  GFF/GTF file with gene and transcript lines)`).
- With `--in-place` the edges cannot be counted without reading every block. For a BED index a
  one-line warning is printed to stderr and a link-less index simply yields no reached rows.
- A `--hops` value that is neither a non-negative integer nor `all`, or a `--direction` other than
  `out` / `in` / `both`, is an error.
- `--hops` together with `--chain` is an error (`--chain and --hops are not supported together
  yet`).

Works with both `-i` (eager) and `--in-place` (`grove_view`). Edge texts are not filtered on.

(printing-chains)=
#### Printing chains

`--chain` prints, after each hit that starts a chain, **every member of the chain in order**:

```text
<member row> <TAB> <chain id> <TAB> <number>      (1 = first member)
```

A chain is a `first:<id>` edge from the start record to the first member, then the `next:` edges
that list the id:

- **GFF/GTF index** — `idx` makes one chain per transcript: its exons in 5′ → 3′ order. The chain
  id is the transcript id.
- **BED index** — you define chains in the [links file](#links-attaching-graph-edges).

With `genes.gg` and `regions.bed` from the [example](#gff-gtf-index-the-linked-gene-model): the
first eight rows are for `q1` (in exon `E1`, under `T1` and `T2`), the last five for `q2` (in an
intron of `T1`, not under `T2`):

```bash
genogrove isec -q regions.bed -i genes.gg --chain
# chr1	101	400	transcript	T2	+
# chr1	101	200	exon	E1	+	T2	1
# chr1	301	400	exon	E2	+	T2	2
# chr1	101	900	gene	G1	+
# chr1	101	900	transcript	T1	+
# chr1	101	200	exon	E1	+	T1	1
# chr1	301	400	exon	E2	+	T1	2
# chr1	801	900	exon	E3	+	T1	3
# chr1	101	900	gene	G1	+
# chr1	101	900	transcript	T1	+
# chr1	101	200	exon	E1	+	T1	1
# chr1	301	400	exon	E2	+	T1	2
# chr1	801	900	exon	E3	+	T1	3
```

- A chain is printed when the query overlaps the record that starts it (here the transcript). The
  full chain is printed, also the members that the query does not touch: `q2` touches no exon and
  still gets the three exons of `T1`. It does not get the chain of `T2`, because it does not
  overlap `T2`.
- A hit that is a member of a printed chain has no row of its own. A hit that starts no chain (the
  gene above) is a plain row. An index with no chain gives plain rows and no message.
- Works with `-t`, `-i` and `--in-place`. `--direction` has no effect on `--chain`.
- In a chain from a BED links file, the walk stops at a member that comes a second time (a loop),
  and at a fork it takes the first edge.
- Every member of every chain is printed, so the output is much larger than the default output on
  a dense query file.

**Examples:**

```bash
# Find overlaps, building the target grove from a BED file
genogrove isec -q regions.bed -t genes.bed

# Search a prebuilt index instead of a BED file
genogrove isec -q regions.bed -i genes.gg

# Write results to a file
genogrove isec -q regions.bed -t genes.bed -o overlaps.bed

# Compressed inputs are handled transparently
genogrove isec -q regions.bed.gz -t genes.bed.gz
```

### match (Compare chains)

Compares chains of intervals from a BED12 file with the chains stored in an index, and reports how
well each pair agrees. A typical use: compare the blocks of spliced reads with the exon chains of
annotated transcripts.

**Usage:**

```bash
genogrove match -q <chains.bed> -i <indexfile> [OPTIONS]
```

The query file can also be given without its flag: `genogrove match reads.bed -i genes.gg` (the
files of the example below).

**Options:**

- `-q, --queryfile <file>`: The query chains, a BED12 file (required). One line is one chain; its
  blocks are the intervals. A line with no blocks is a chain of one interval
- `-i, --indexfile <file>`: A prebuilt `.gg` index with chains (required): a GFF/GTF index, which
  has one chain per transcript (its exons), or a BED index with `first:<id>` / `next:<id>`
  [links](#links-attaching-graph-edges)
- `--in-place`: Read only the blocks of the index that a query touches
- `--tolerance <N>`: A boundary of a query interval matches when it differs from the boundary of
  the chain member by at most `N` bases (default: 0)
- `--strict-ends`: Compare also the start of the first query interval and the end of the last one
- `-o, --outputfile <file>`: Output destination (default: stdout; the name `stdout` always means
  standard output)

**Output.** One row for each pair of a query chain and a stored chain that has a member under one
of the query blocks:

```text
<query id> <TAB> <target id> <TAB> <class> <TAB> <matched>/<total>
```

- `<query id>` is column 4 of the BED line (`.` if it has none). `<target id>` is the transcript
  id, or the chain id of a chain from a links file.
- `<matched>/<total>` is the number of query blocks that match, and the number of query blocks.
- There is no row when no block matches, and `match` does not choose a best match: a query can have
  several rows.

| Class | Meaning |
|---|---|
| `full` | every block matches, in order, and the stored chain has no more members |
| `contained` | every block matches, in order, and the stored chain is longer |
| `partial` | at least one block matches, and a block does not match or a member is skipped |

**Match rule.** A block matches a member of the chain when it overlaps that member and no other
member of the chain, and the two have the same start and end. By default the start of the first
block and the end of the last block are free: an overlap is enough there, because a read can start
and end inside an exon. A block that runs over an intron (it overlaps two exons) matches nothing.

**Coordinates.** `match` converts both files to one coordinate system before it compares them, so
a BED block `300-400` (0-based, half-open) and a GTF exon `301-400` (1-based, inclusive) have the
same start and end.

**Example.** In `genes.gg` from the [example](#gff-gtf-index-the-linked-gene-model), transcript
`T1` has the exons 101-200, 301-400 and 801-900; `T2` has the first two. The query file `reads.bed`
has one BED12 line (TAB-separated). Its chain `r` has two blocks, on exon 2 and exon 3, and starts
20 bases after the start of exon 2:

```text
chr1  320  900  r  0  +  320  900  0  2  80,100  0,480
```

```bash
genogrove match -q reads.bed -i genes.gg
# r	T1	contained	2/2
# r	T2	partial	1/2
```

| Options | Row for `r` and `T1` |
|---|---|
| none | `r  T1  contained  2/2` |
| `--strict-ends` | `r  T1  partial  1/2` |
| `--strict-ends --tolerance 20` | `r  T1  contained  2/2` |

**`--tolerance N`.** The boundary can differ by up to `N` bases, to the inside or to the outside.
The block must still overlap exactly one member of the chain: a block that lies 5 bases after an
exon does not match with `--tolerance 10`, and a block that reaches into the next exon does not
match. With a large tolerance, two query blocks can match the same member; the class is then
`partial`, and both blocks are in the `<matched>` count.

**`--strict-ends`.** The two outer ends of the query are compared too, with the same tolerance.
This also holds for a query that covers only the middle of a chain, and for a query of one interval
(both of its ends are compared).

**Strand.** A query with `+` or `-` is compared only with chains of that strand; a query with `.`
or no strand column is compared with both. A chain with no strand (a BED index with no strand
column) is not checked.

**Good to know:**

- The blocks of a line are sorted, and a block of size 0 is left out.
- An index with no chain gives no row and no message.
- The classes are close to those of other tools: `full` to gffcompare `=` and SQANTI FSM,
  `contained` to gffcompare `c` and SQANTI ISM.

### Index-then-search workflow

Build an index once, then reuse it across many queries:

```bash
# 1. Build the index from a target BED file
#    Writes targets.gg and prints "Index written to targets.gg" on success.
genogrove idx targets.bed -o targets.gg

# 2. Search the prebuilt index — no need to re-parse targets.bed
#    Writes overlapping BED records to stdout (use -o to redirect to a file).
genogrove isec -q regions.bed -i targets.gg
```

## Supported Formats

Currently supported:

- BED format (`.bed`, `.bed.gz`) — for query and target input, for `idx` links (`-l`), and as the
  BED12 query of `match`
- GFF/GTF format (`.gff`, `.gff3`, `.gtf`, gzip-compressed variants) — for query and target input,
  and for `idx` links (`-l`, with a tag column)
- VCF/BCF format (`.vcf`, `.vcf.gz`, `.bcf`) — for `isec` query input only (`-q`); see
  [VCF/BCF queries](#vcf-bcf-queries)
- `.gg` index files (produced by `idx`) — for the `isec -i` and `match -i` target; their graph
  edges can be followed with [`isec --hops`](#following-graph-edges)

```{note}
The query type and the target/index type are independent — a BED query may run against a GFF index
and vice versa (see [Cross-type queries](#cross-type-queries)). The `.gg` `payload_type` byte
(`0x05` BED, `0x04` GFF) records which payload an index holds, and the output follows it.
```

Planned support:

- VCF/BCF as a target/index payload type (currently query-only)
- Honoring `INFO/END` for structural / symbolic variants (currently mapped positionally by `len(REF)`)
