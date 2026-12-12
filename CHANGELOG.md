# Changelog

All notable changes to the genogrove documentation project will be documented in this file.

## 2026-12-12

### Fixed
- Custom key types: a key with a start and an end needs `is_interval`, `get_start()` and `get_end()`; without them `intersect` gives wrong results. The `CustomInterval` example has the three members, runs a query and prints the result ([#321](https://github.com/genogrove/docs/pull/321), closes [#311](https://github.com/genogrove/docs/issues/311))
- Insertion performance: no "O(1)" for sorted insertion, the bulk build spreads the keys evenly and leaves almost full leaves, and the benchmark example compiles (`size_t`, includes, `main()`) ([#321](https://github.com/genogrove/docs/pull/321), closes [#312](https://github.com/genogrove/docs/issues/312), closes [#313](https://github.com/genogrove/docs/issues/313))
- I/O guide: when a reader fails (at construction or during iteration), the first-line check of the BED and GFF readers, what `get_current_line()` counts with and without a region, `e.what()` in the `catch` block, and `tabix_reader` for BED and GFF only ([#321](https://github.com/genogrove/docs/pull/321), closes [#314](https://github.com/genogrove/docs/issues/314))
- Serialization format page: an internal block holds the block id of each child, the depth limit counts levels below the root, and what a view and `grove::deserialize` each check ([#321](https://github.com/genogrove/docs/pull/321), closes [#316](https://github.com/genogrove/docs/issues/316))
- Build requirements: htslib is found through `pkg-config` only (`PKG_CONFIG_PATH`, not `HTSLIB_ROOT`), also for a project that uses `find_package(genogrove)`; Apple Clang 17 in the quickstart ([#321](https://github.com/genogrove/docs/pull/321), closes [#317](https://github.com/genogrove/docs/issues/317))
- Grove and graph guides: how long the `owns()` set lives, the cost of removing all edges of a key, and the predicate rule for `remove_edges_if` ([#321](https://github.com/genogrove/docs/pull/321), closes [#319](https://github.com/genogrove/docs/issues/319))
- Serialization guide: a Python `Grove` file needs the three-type grove in C++ also without edges, and a Python `Registry` file needs a payload type that is not `std::string`; the C++ tab has a complete reader program ([#339](https://github.com/genogrove/docs/pull/339), closes [#322](https://github.com/genogrove/docs/issues/322))
- Serialization format page: the tree-order check is a check of the view only, `flanking` reads no `next` link, a view checks an edge target only when a graph query follows the edge, and the first number of a node block; new entries for the header rules, the 512-key limit of an external block, the 1 GiB limit of a block, the `gg_header` errors and the SIF output of a grove without links ([#339](https://github.com/genogrove/docs/pull/339), closes [#323](https://github.com/genogrove/docs/issues/323))
- Partial reading page: the block-count assert holds for the one-block example file, `open` also reads the length of each block, and the first query on an index reads the right edge of two trees ([#339](https://github.com/genogrove/docs/pull/339), closes [#324](https://github.com/genogrove/docs/issues/324))
- VCF guide: `end` is the reference span that htslib reports (`END`, and `SVLEN` for `<DEL>`, `<DUP>` and `<CNV>` with htslib 1.22 or later, not for `<INS>`); a missing number is `INT32_MIN` or a NaN, and the examples test for it; a String INFO field with several values is one string ([#339](https://github.com/genogrove/docs/pull/339), closes [#325](https://github.com/genogrove/docs/issues/325))
- Glossary: the B+ tree entry describes the overlap search of 0.28.0 for range keys and for point keys; the registry entry names the tag ([#339](https://github.com/genogrove/docs/pull/339), closes [#330](https://github.com/genogrove/docs/issues/330))
- Graph guide: `compact()` on a loaded grove can change the order of incoming edges; the two-argument `add_edge` on a grove with edge metadata stores an empty value; through a `find_edge` iterator change only the metadata; an example for a read-only grove ([#339](https://github.com/genogrove/docs/pull/339), closes [#333](https://github.com/genogrove/docs/issues/333))

### Added
- C++ reference: entries for `serialization_traits<std::string>` (format and the 4 GiB cut), the constants `sorted` and `bulk`, and the concept `flanking_predicate`; `get_order()`, `get_query()` and the `key` constructors in the C++ guide tabs ([#339](https://github.com/genogrove/docs/pull/339), part of [#336](https://github.com/genogrove/docs/issues/336))
- Grove guide (Python): `get_index_names()` and `keys(index=None)` on the eager groves, with examples ([#340](https://github.com/genogrove/docs/pull/340), closes [#293](https://github.com/genogrove/docs/issues/293), closes [#309](https://github.com/genogrove/docs/issues/309))
- Data type pages (Python): `copy.copy`, `copy.deepcopy` and `pickle` for `GenomicCoordinate`, `Numeric` and `Kmer`; `<=` and `>=` on `Key`; a `pathlib.Path` for each path argument ([#340](https://github.com/genogrove/docs/pull/340), closes [#310](https://github.com/genogrove/docs/issues/310))
- I/O guide: the field rules of the BED reader (score, strand, thickness, color, column groups) with their messages, the values of the BAM `mate` field, and the detector error for a file that cannot be opened ([#321](https://github.com/genogrove/docs/pull/321), closes [#315](https://github.com/genogrove/docs/issues/315))
- CLI page: `-h, --help`, the positional forms of `isec` and `match`, the reserved output name `stdout`, the `protein_id` copy and the attribute-name error of a GFF/GTF index ([#321](https://github.com/genogrove/docs/pull/321), closes [#318](https://github.com/genogrove/docs/issues/318))
- C++ reference: entries for `key_type_base`, `registry_value`, `has_serialize`, `has_deserialize`, `file_reader_base`, `cigar_string`, `sam_tag_value`, `sam_tags` and `vcf_info` ([#321](https://github.com/genogrove/docs/pull/321), closes [#320](https://github.com/genogrove/docs/issues/320))

### Changed
- The Python docs build and the version examples use pygenogrove 0.11.0, which bundles genogrove 0.28.0 (`requirements.txt`, `conf.py`, `installation.md`) ([`0810181`](https://github.com/genogrove/docs/commit/0810181))
- Bulk insert (Python): `insert_bulk` raises `ValueError` for a list that is not in order and for a key below the largest key of the index, with the grove unchanged; `insert_sorted` makes no check ([#340](https://github.com/genogrove/docs/pull/340), closes [#295](https://github.com/genogrove/docs/issues/295))
- BED guide (Python): `thickness`, `item_rgb` and `blocks` of a `BedEntry` are returned as copies, and `to_coordinate()` raises `ValueError` for an unknown strand ([#340](https://github.com/genogrove/docs/pull/340), closes [#296](https://github.com/genogrove/docs/issues/296))
- Graph guide (Python): `add_edge`, `link_if` and `link_with` raise `ValueError` for a key that is not a live key of the grove ([#340](https://github.com/genogrove/docs/pull/340), closes [#301](https://github.com/genogrove/docs/issues/301))
- Serialization format page and GFF guide (Python): a `GffGrove` file from pygenogrove 0.10.1 or earlier cannot be read with 0.11.0; `GffEntry.attributes` does not store an empty list and rejects a NUL character ([#340](https://github.com/genogrove/docs/pull/340), closes [#308](https://github.com/genogrove/docs/issues/308))

## 2026-12-10

### Added
- GFF guide (Python): `GffEntry.attributes` is `dict[str, list[str]]` and keeps every value of a repeated name; `get_attributes(key)` replaces `get_attribute(key)`; the single-value helpers read the first value, with the exception for a line with several parents; a script that reads and changes attributes, with its output; the changes for code written for pygenogrove 0.10.0 ([#307](https://github.com/genogrove/docs/pull/307), closes [#292](https://github.com/genogrove/docs/issues/292))
- Serialization format page (Python): what pygenogrove 0.10.0 and 0.10.1 read from the `GffGrove` files of each other, and when to build the grove again from the GFF/GTF file ([#307](https://github.com/genogrove/docs/pull/307), closes [#292](https://github.com/genogrove/docs/issues/292))

### Changed
- The Python docs build and the version examples use pygenogrove 0.10.1 (`requirements.txt`, `conf.py`, `installation.md`); macOS wheels need macOS 15 or newer, with the advice for macOS 14 ([#307](https://github.com/genogrove/docs/pull/307))

## 2026-12-09

### Added
- CLI page: the new `match` command (`--tolerance`, `--strict-ends`, the classes `full`, `contained` and `partial`); `isec --chain`, `-u/--unique`, `--invert` and `-c/--count`; the build command with `-DBUILD_CLI=ON`; the example files `genes.gtf`, `regions.bed` and `reads.bed`, so that the commands can be run as shown ([#306](https://github.com/genogrove/docs/pull/306), closes [#304](https://github.com/genogrove/docs/issues/304))
- GFF guide and C++ reference: the class `gff_attributes` behind `gff_entry::attributes` (several values for one name, `first`, `values`, `at`, `add`, `set`, `for_each`), `get_attributes()`, and how to change code written for 0.27.x ([#306](https://github.com/genogrove/docs/pull/306), closes [#284](https://github.com/genogrove/docs/issues/284))
- Grove guide: `grove::owns()` with its answers, cost, memory and rules; `overlaps_any()` on `grove` and `grove_view`; bulk insert that moves the data of a container passed with `std::move`; a "When an insert throws" section; the `compact()` guarantee; the move rules for `grove` and `graph_overlay` ([#306](https://github.com/genogrove/docs/pull/306), closes [#297](https://github.com/genogrove/docs/issues/297), closes [#302](https://github.com/genogrove/docs/issues/302), closes [#299](https://github.com/genogrove/docs/issues/299), closes [#287](https://github.com/genogrove/docs/issues/287))
- BED guide: the BED12 block limit and block bounds, and `bed_reader::extra_fields()` with a loop example ([#306](https://github.com/genogrove/docs/pull/306), closes [#285](https://github.com/genogrove/docs/issues/285))
- Serialization format page: a "Checks on a damaged file" section (tree depth limit of 128 levels, block checks, the exception types), the two grove stream errors, and the note that a `grove_view` query can throw, not only `open()` ([#306](https://github.com/genogrove/docs/pull/306), closes [#289](https://github.com/genogrove/docs/issues/289), closes [#290](https://github.com/genogrove/docs/issues/290))
- Installation page: `find_package(genogrove 0.28 CONFIG REQUIRED)` with the install layout and the same-minor-version rule, the target name for each integration method, and a table of the CMake options with their defaults ([#306](https://github.com/genogrove/docs/pull/306), closes [#288](https://github.com/genogrove/docs/issues/288), closes [#298](https://github.com/genogrove/docs/issues/298))
- Glossary: an entry for `chain` ([#306](https://github.com/genogrove/docs/pull/306))

### Changed
- Docs updated to genogrove v0.28.0: the version in `conf.py`, the README badge and the `cli.md` sample ([#306](https://github.com/genogrove/docs/pull/306), closes [#291](https://github.com/genogrove/docs/issues/291), closes [#300](https://github.com/genogrove/docs/issues/300), closes [#303](https://github.com/genogrove/docs/issues/303), closes [#305](https://github.com/genogrove/docs/issues/305))
- CLI page: `idx` on a GFF/GTF file builds a linked gene model (shared exons, `transcript` / `first:` / `next:` edges) with a supported input layout; `idx --links` takes a tag column for a GFF/GTF index; the default order is 64; the new meaning of `-s`; six-column GFF output rows; `--hops` follows every graph edge; the output file rules (an output that is an input is rejected, the write goes through a temporary file) ([#306](https://github.com/genogrove/docs/pull/306), closes [#304](https://github.com/genogrove/docs/issues/304), closes [#286](https://github.com/genogrove/docs/issues/286))
- Serialization pages: the payload tags are `0x04` (GFF) and `0x05` (BED); an index from `genogrove idx` of 0.27.x or earlier must be created again; a grove of `gff_entry` saved by 0.27.x must be built again from the GFF/GTF file, because 0.28.0 does not reject it and cannot read it correctly; the partial reading example checks the file header before it opens a view on a CLI index ([#306](https://github.com/genogrove/docs/pull/306))
- The required Apple Clang version is 17 or newer on the installation page, the quickstart and the front page ([#306](https://github.com/genogrove/docs/pull/306))

## 2026-10-30

### Added
- Reader record conversions: `to_interval()` and `to_coordinate()` on BED, GFF, SAM/BAM and VCF records (C++), and `to_coordinate()` in Python, with the strand source and the throwing rules for each record type; the loading snippets, the examples and the front page use them instead of hand-written coordinate arithmetic ([#283](https://github.com/genogrove/docs/pull/283), closes [#276](https://github.com/genogrove/docs/issues/276), closes [#279](https://github.com/genogrove/docs/issues/279))
- GFF3-aware ID helpers: `get_gene_id()` and `get_transcript_id()` fall back to the GFF3 `ID` and `Parent` attributes, the new `get_parent_ids()` returns every `Parent` id, and the transcript graph example shows how to file a shared exon under each transcript ([#283](https://github.com/genogrove/docs/pull/283), closes [#274](https://github.com/genogrove/docs/issues/274), closes [#279](https://github.com/genogrove/docs/issues/279))
- Serialization guide: a "Portability across platforms" section that lists what is portable in a `.gg` file (integers, enums, `float`, `double`, and `std::size_t` positions as 8 bytes) and what is not (`long`, `unsigned long`, `wchar_t`, `long double`, and plain structs written as raw bytes), with the fix for each, and the step to re-create indexes written by genogrove 0.26.x or earlier ([#282](https://github.com/genogrove/docs/pull/282), closes [#277](https://github.com/genogrove/docs/issues/277))

### Fixed
- Serialization guide: the custom key type example writes `start` and `end` with `write_size` and `read_size` instead of raw `size_t` bytes; the custom data type examples use `serializer<double>` (Option 1) and a concrete `serialization_traits` specialization with `write_le` and `read_le` (Option 2), and both now show their includes; the "What is saved" list no longer says `gio::thick_info` serializes automatically, because it has its own `serialize` and `deserialize` ([#282](https://github.com/genogrove/docs/pull/282), closes [#277](https://github.com/genogrove/docs/issues/277))
- Custom key types guide: the persistence paragraph tells users to write each field with a fixed-width type and points to the portability section ([#282](https://github.com/genogrove/docs/pull/282))

### Changed
- The Python docs build and the version examples use pygenogrove 0.10.0 (`requirements.txt`, `conf.py`, `installation.md`) ([#283](https://github.com/genogrove/docs/pull/283), closes [#279](https://github.com/genogrove/docs/issues/279))

## 2026-10-29

### Added
- C++ reference: entries for `file_reader` and `file_reader_iterator` in `io.md`, and a new Utility page for the little-endian I/O helpers in `le_io.hpp` (`wire_scalar`, `write_le`, `read_le`, `write_size`, `read_size`), with a lead sentence on each new entry ([#281](https://github.com/genogrove/docs/pull/281), closes [#280](https://github.com/genogrove/docs/issues/280))
- Serialization format page: a "Type check on read" section that describes the stream type tag (key kind, payload present, edge metadata present), the `std::runtime_error` / `RuntimeError` on a mismatch with an example message, and what the tag does not record ([#281](https://github.com/genogrove/docs/pull/281), closes [#275](https://github.com/genogrove/docs/issues/275))

### Changed
- Docs updated to genogrove v0.27.0: the version in `conf.py`, the README badge, the `cli.md` title and the `installation.md` example output ([#281](https://github.com/genogrove/docs/pull/281), closes [#278](https://github.com/genogrove/docs/issues/278))
- Serialization guide: the current `.gg` format is 0.4 (version table with a new 0.4 row, the no-back-compat warning, the error message, the header table, the `grove_view` requirements, the C++ structure reference and the glossary); the notes that said the stream records no types now say what the type tag records, and the CLI-index-from-Python note says the open fails with `RuntimeError` ([#281](https://github.com/genogrove/docs/pull/281), closes [#275](https://github.com/genogrove/docs/issues/275))

## 2026-10-28

### Added
- Glossary: `O(1)`, `O(log n)` and `O(n)` are separate term names (the single `O(log n), O(n)` entry could not be targeted by `{term}`); `leaf` and `internal node` stacked under `node`; new entries `half-open`, `parallel edge`, `block`, `htslib`, `bgzip` / `tabix`, `concept`, `move-only`, `std::optional`, `trivially copyable` and `hash`, each linking the page that explains it ([#270](https://github.com/genogrove/docs/pull/270), refs [#258](https://github.com/genogrove/docs/issues/258))

### Changed
- Guide examples: the C++ and Python tab of each example now encode the same thing — the same data, names, coordinates, payloads, file names, operations and printed output — across the quickstart, installation, examples, grove, graph, data types, I/O and serialization pages, performance and thread safety; the C++ strand demo, the Python three-key comparison, the registry round trip, the flanking predicate and the edge model match in both tabs; each place where the tabs differ on purpose says so in one sentence; Python tabs that lack a feature say what already covers it; the Python tabs gained the `try` / `except` and the `threading.Lock` example that the C++ tabs had ([#272](https://github.com/genogrove/docs/pull/272))
- Grove guide `loading_data.md` converted to the per-section tab layout (Coordinates, Loading BED files, Loading GFF/GTF files, Loading BAM/SAM files, Loading large files faster, Keeping the whole record: typed groves) and added to the tab-parity check; the page opens with what a grove, key, index and payload are and a two-line sample BED file; the Python tab gained a BAM example, a bulk-loading example, the BAM filter options and the exceptions for bad records, and its attribute lists now link the I/O pages ([#271](https://github.com/genogrove/docs/pull/271), refs [#258](https://github.com/genogrove/docs/issues/258))
- I/O guide (`guide/io/{index,bed,gff,bam,vcf,fasta,region_access}.md`): glossary terms linked at first use in both tabs; small sample files (BED, GTF, SAM, VCF) on the format pages; `region_access.md` starts with preparing the bgzip and tabix index and uses one set of file names; plain-language explanations of the VCF, BAM, GFF and FASTQ vocabulary, `std::optional` / `Optional`, `std::variant` values and the INFO lookup; the fragment snippets name where `g`, `key` and the aliases come from, and the C++ header readers no longer reuse the name `reader` ([#268](https://github.com/genogrove/docs/pull/268), refs [#258](https://github.com/genogrove/docs/issues/258))
- Serialization guide (`guide/serialization/{index,partial_reading,format}.md`): glossary terms linked at first use in both tabs; plain-language leads before the by-value, `const`, non-seekable and exception passages; the first snippets say which file they need (`grove.gg` from the saving example, `index.gg` from `genogrove idx`, `features.bed`); the Python tabs list which view class opens which grove class and no longer show C++ types; repeated passages in `format.md` and `partial_reading.md` merged; the old-index warning says which version to rebuild from and how to read the installed version; the SIF section says how to open the file in Cytoscape ([#267](https://github.com/genogrove/docs/pull/267), refs [#258](https://github.com/genogrove/docs/issues/258))
- Data types guide (`guide/data_types/{index,interval_coordinate,numeric,kmer,key,registry}.md`): glossary terms linked at first use in both tabs; plain-language explanations of `constexpr`, `std::hash`, concepts, the k-mer bit packing and mask, `explicit` constructors, sentinel values and the registry locking vocabulary; the coordinate rules on `index.md` as a short list that links the `half-open` term; a note that the C++ snippets are fragments to put in `main()`; `key.md` defines value and key without a circle and explains `insert_data` against `insert`; the registry page opens with a concrete use and explains `reset()` against `clear()`; C++ details removed from the Python tabs ([#269](https://github.com/genogrove/docs/pull/269), refs [#258](https://github.com/genogrove/docs/issues/258))
- Grove guide (`guide/grove/{index,inserting,querying,removing,custom_key_types,loading_data}.md`): glossary terms linked at first use in both tabs; plain-language leads before the C++-heavy passages; snippets made self-contained (imports, aliases, `main`, literal data) or marked as continuing from a named example; tab symmetry restored for the order-2 reason, indices appearing on first insert, strand-matching advice, flanking null cases and the compaction advice; the Python `loading_data.md` tab names the exception for an unreadable file and points to `BamReader` ([#266](https://github.com/genogrove/docs/pull/266), refs [#258](https://github.com/genogrove/docs/issues/258))
- Graph guide (`guide/graph/{index,building,navigating,editing}.md`): glossary terms linked at first use in both tabs; plain-language leads before the C++-heavy passages (`std::monostate`, `std::variant`, `std::invocable`, `std::predicate`, by-value returns, dereferencing); one sentence on `index.md` defines universal / point / typed groves and labelled / unlabelled edges; signature blocks labelled; the bulk-insert and edge-removal examples now carry literal data and continue from a named grove instead of placeholders (`exon_data`, `items`, `hub`, `bed`); tab symmetry restored where one tab explained availability, callback rules or `remove_key` and the other did not ([#265](https://github.com/genogrove/docs/pull/265), refs [#258](https://github.com/genogrove/docs/issues/258))

### Fixed
- Guide examples: pygenogrove releases the GIL in `insert_bulk` only, not in `insert` or `insert_sorted`, and the performance and thread-safety pages now agree; C++ `gst::bulk` sorts the data and only `gst::sorted, gst::bulk` needs sorted input, as Python `insert_bulk` does by default; the per-record BAM, VCF, BED and GFF loaders no longer use the unchecked sorted path; the typed-grove C++ example uses `genomic_coordinate` keys so that `BedGrove` can load the file; the Python "linking consecutive keys" example builds the same graph as C++ instead of adding a parallel edge; the ThreadSanitizer advice says to build genogrove and the program with `-fsanitize=thread` (`ENABLE_SANITIZER` covers address and undefined-behaviour checks only); a query result must be used while the lock is held because `compact()` invalidates key handles; a bare JSON number or string works as a Python payload, so the dict in the examples is a label ([#272](https://github.com/genogrove/docs/pull/272))
- Grove guide `loading_data.md`: the C++ BAM example skips reads that use no reference bases instead of building an invalid interval; the per-record examples no longer use `gst::sorted`, and the large-file section gives the real key order (start, then end; for Python `GenomicCoordinate` also strand `*`, `.`, `+`, `-`), says that a start-sorted BAM is not enough and that new keys must be strictly greater, so duplicates break it; the GFF examples accept the GFF3 `ID` attribute when `gene_id` is absent, so a GFF3 file no longer loads zero genes; the typed-grove C++ snippet is a full program with the grove declared before the loop ([#271](https://github.com/genogrove/docs/pull/271))
- I/O guide: `gst::sorted` and `presorted=True` need records sorted by start and then by end, which a coordinate-sorted BAM or a position-sorted VCF does not guarantee; `insert_bulk` sorts only the list it gets and, on an index that already holds keys, needs every new key to be greater than the existing ones whatever `presorted` says (the BED example now bulk-inserts into a new grove); the reader constructors are shown as the two real overloads (path, and path with options); `skip_filtered` keeps records with FILTER `.`; the region-access cost sentence links the `O(n)` term ([#268](https://github.com/genogrove/docs/pull/268))
- Serialization guide: a block holds all its keys and payloads first, then the next-leaf id, then the outgoing and incoming edge lists of every key (the page had put each key's edge lists right after the key); an external-key block holds up to 512 keys; a flanking predicate runs for leaf candidates only but can make a search visit more nodes, or a view read more blocks, because a rejected candidate does not help prune subtrees (also corrected in `guide/grove/querying.md`); `file` does not identify a `.gg` file, so only `xxd` is shown; the C++ snippets are no longer called complete programs ([#267](https://github.com/genogrove/docs/pull/267))
- Data types guide: `INT_MIN` is the default `numeric` value but also a valid key (`numeric{}` equals `numeric{INT_MIN}`), so it cannot mark missing data; a custom registry payload that holds a `std::string` is not trivially copyable and needs its own `serialize` / `deserialize` or a `serialization_traits` specialisation; the registry persistence example closes the output file before it reads the file back; `is_valid` for k-mers checks the base characters only, and a valid sequence of more than 32 bases fails in the constructor; the unsupported MSVC padding claim for `key` is removed ([#269](https://github.com/genogrove/docs/pull/269))
- Grove guide: an out-of-order bulk append is not checked and throws nothing — it silently corrupts the tree order — in both tabs and in `performance.md`, which had said it throws; a sorted insert is no longer called O(1) (it skips the search but updates the ancestor chain), also in `performance.md`; a `'+'` or `'.'` query also matches stored `'*'` keys, and results of an all-index `intersect` have no defined order between indices; the readers in the loading examples are created inside the `try`, since the constructor throws on an unreadable file; sort commands for bulk loading add the end column; `BedKey.data` is a live typed record, not an added attribute; changing a payload on the universal `Grove` means `remove_key` and a new `insert`; the order-2 reason concerns internal nodes; the flanking predicate runs at leaves while internal-node pruning never uses it ([#266](https://github.com/genogrove/docs/pull/266))
- Glossary: automatic payload serialization requires a trivially copyable **and** default-constructible type; a raw-pointer member passes that check but would be saved as an address, so such types need custom `serialize` / `deserialize` like `std::string` holders do — the entry had called pointer holders non-trivially-copyable ([#270](https://github.com/genogrove/docs/pull/270))
- Graph guide: edge removal costs are no longer stated as O(degree) / O(E) — each deletion also updates the other endpoint's edge list, so clearing a hub or removing most edges with `remove_edges_if` costs more than the candidate scan; `M` in `add_edge` is a deduced parameter accepting anything convertible to the edge type, not the edge type itself; `results`, not `get_keys()`, is the C++ counterpart of Python's `QueryResult` ([#265](https://github.com/genogrove/docs/pull/265))

## 2026-10-27

### Added
- Added `guide/quickstart.md` to the User Guide, right after installation in the toctree: a complete first program in C++ and Python (create a grove, insert three named intervals, intersect a region, print the hits) with the install one-liners and prerequisites, the compile/run lines and the exact expected output, troubleshooting lines for the common compile, link and `ModuleNotFoundError` failures, glossary `{term}` links at first use, and a where-next list; `user_guide.md` routes installation → quickstart → grove and `index.md`'s Getting Started points to it first ([#263](https://github.com/genogrove/docs/pull/263), closes [#245](https://github.com/genogrove/docs/issues/245))
- Added `guide/glossary.md` to the User Guide (toctree entry and a pointer sentence in `user_guide.md`), built on the Sphinx `glossary` directive so pages can link terms with `{term}`: genogrove's own vocabulary (grove, the three meanings of *index*, key / key handle, key type, payload, `QueryResult`, 0-based closed with the reader conversions, strand, overlap, flanking, order, sorted / bulk insert, compact, graph overlay, edge, edge metadata, external key, hop / seed, registry, interning, k-mer, serialization / deserialize, `.gg` file, format version, view / eager, SIF, CLI, genogrove / pygenogrove) and the programming terms the tabs rely on (B+ tree, node, handle, pointer, template, const, overload, predicate, lambda, iterable, stream, seekable, zlib, magic, singleton, exception mapping, strong exception guarantee, nodiscard, GIL, thread-safe, O(log n)), each entry linking to the page that explains it ([#262](https://github.com/genogrove/docs/pull/262), closes [#248](https://github.com/genogrove/docs/issues/248))

### Changed
- `guide/examples.md` converted to the per-section tab layout (BED, GFF/GTF, transcript graphs, saving and reloading) and moved in the `user_guide.md` toctree from between graph and I/O to after serialization, so it follows every concept page it combines; the Python tab gained a `GffReader` → `GffGrove` example with an attribute lookup and the transcript-graph example now reads exons from a file like the C++ one; a new "Saving and reloading" section in both tabs covers `serialize`, `deserialize` and querying the file through `grove_view` / `GroveView`; the intro points to the quickstart for building and running and each section states what its input must contain and what it prints ([#264](https://github.com/genogrove/docs/pull/264), closes [#251](https://github.com/genogrove/docs/issues/251))
- Replaced `guide/serialization.md` with three pages under `guide/serialization/` in the per-section tab layout — `index.md` (saving and loading, what is saved, registry + grove, custom key and data types, streams and errors), `partial_reading.md` (opening a view, querying, following graph edges, introspection, the full `grove_view` / `GroveView` Methods list with the edge-carrying-only methods set apart, semantics) and `format.md` (on-disk mechanics only, format versions and compatibility, the `.gg` file header with the `gg_header` Methods list, SIF export); Python tabs state what already covers custom key / data types (fixed key types, JSON payloads) and that pygenogrove binds a single `Registry` whose file maps to `registry<std::string, void, std::string>` in C++; links repointed in `cli.md`, `user_guide.md`, the grove / graph / data_types guides and the C++ and Python reference pages ([#261](https://github.com/genogrove/docs/pull/261), refs [#249](https://github.com/genogrove/docs/issues/249))
- Replaced `guide/data_types.md` and rewrote `guide/data_types/key.md` and `registry.md` as six pages under `guide/data_types/` in the per-section tab layout — `index.md` (the four key types in one table, which to use, the 0-based closed convention, the shared `key_type_base` interface, the never-change-a-stored-key rule), `interval_coordinate.md`, `numeric.md`, `kmer.md`, `key.md`, `registry.md` — each class section as a field table followed by a Methods list, with explicit Python tabs where a C++ feature has no counterpart (`interval`, tagged registries, custom key types); links repointed in `user_guide.md`, `guide/grove/index.md`, `reference/python/coordinates.md` ([#259](https://github.com/genogrove/docs/pull/259), closes [#249](https://github.com/genogrove/docs/issues/249), refs [#248](https://github.com/genogrove/docs/issues/248))
- I/O guide: each record class (`bed_entry` / `BedEntry`, `gff_entry` / `GffEntry`, `sam_entry` / `SamEntry`, `fasta_entry` / `FastaEntry`, `vcf_entry` / `VcfEntry`, `sample_genotype` / `SampleGenotype`) now lists its own methods next to its field table in both tabs, with the Python-only `to_coordinate()` / `to_dict()` helpers and the FLAG tests on `aln.flags` (`AlignmentFlags`) documented where they live; this field-table-plus-Methods shape is the convention for every class section going forward (noted in `tools/check_tab_parity.py`) ([#256](https://github.com/genogrove/docs/pull/256))
- Replaced `guide/io.md` with `guide/io/index.md`, `bed.md`, `gff.md`, `bam.md`, `fasta.md`, `vcf.md` and `region_access.md` in the per-section tab layout: format table with native coordinates and the conversion table up front, one page per format with record field tables in both languages, and `region_access` with the sort / `bgzip` / `tabix` / `bcftools` preparation steps; links repointed in `user_guide.md`, `guide/performance.md`, `guide/data_types.md` and `reference/python/io.md` ([#255](https://github.com/genogrove/docs/pull/255), refs [#249](https://github.com/genogrove/docs/issues/249))

### Fixed
- Examples: the transcript-graph example needs GTF input, since `get_transcript_id()` reads the GTF attribute and GFF3 exons use `Parent` (format-aware helpers requested upstream as genogrove/genogrove#594), and now sorts each transcript's exons into transcription order per strand before adding edges — minus-strand transcripts were chained backwards; the Python BED example queried with strand `"."`, which matched unstranded entries only, now `"*"`; the C++ GFF example normalises the GFF `?` strand, which `genomic_coordinate` rejects with an exception the example's `catch` did not cover ([#264](https://github.com/genogrove/docs/pull/264))
- Installation guide: pygenogrove wheels exist for Linux x86_64 (glibc) and Apple Silicon macOS 14+ only; on other platforms `pip install pygenogrove` builds from the source distribution and needs the C++ prerequisites — the page previously said nothing else is ever needed ([#263](https://github.com/genogrove/docs/pull/263))
- Serialization guide: format 0.3 shipped in genogrove v0.26.1, not v0.26.0 (0.2 spans 0.25.0 – 0.26.0); the flanking result is read through `get_predecessor()` / `get_successor()`; the node methods are `serialize_block` / `deserialize_block`; a file written by `serialize()` is not what `isec -i` expects (the CLI writes a 12-byte header first) and `idx` writes a `std::string`-edge grove; a two-parameter C++ `grove<genomic_coordinate, std::string>` reads only an edgeless Python `Grove` file, since every edge writes JSON metadata; the Python `BedGroveView.open(..., data_offset=12)` recipe for CLI indexes was removed — the CLI's `interval` keys and `std::string` edges do not match the Python views' `GenomicCoordinate` keys and void edges (requested upstream as genogrove/pygenogrove#117 and genogrove/genogrove#593) ([#261](https://github.com/genogrove/docs/pull/261))
- Data types guide: `interval::to_string()` prints `"[100,200]"` without a space (also in `guide/grove/inserting.md`); `compact()` invalidates every indexed key pointer, not only removed ones (also in `guide/grove/index.md` and `inserting.md`); `key_type_base` has six operations and serialization is separate; `kmer`'s sequence constructor is not `constexpr`; `registry::intern` throws on the entry after the pool holds `null_id` entries; `Kmer(encoding, k)` gives `TypeError` for `k > 255`; Python hash values are value-equal, not integer-equal, to C++; `Key` equality is per key class; the zero-overhead `sizeof` claim holds on GCC/Clang only ([#259](https://github.com/genogrove/docs/pull/259))
- Python API reference: the overloaded pygenogrove methods (`BedGrove` / `GffGrove` `insert` and `insert_bulk`, `flanking`, `intersect`, `Registry.intern`, the `__init__` overloads) now render each overload under an "Overload N" heading with its own Parameters / Returns lists instead of failing with docutils `CRITICAL: Unexpected section title`; a `conf.py` autodoc hook dedents pybind11's indented overload bodies before napoleon runs (upstream docstring fix requested in genogrove/pygenogrove#116) ([#260](https://github.com/genogrove/docs/pull/260))
- I/O guide (Python tabs): `GffEntry.is_gff3()` exists (the page briefly claimed it did not); the FLAG predicates and `has_flag()` are on `aln.flags`, not `SamEntry`; `vcf.md`: `is_snp()` requires exactly one ALT, `is_symbolic_allele()` also covers `.`, `<…>` and breakends, `VcfEntry.to_coordinate()` raises `ValueError` for a zero-length record, `is_hom_ref()` is false for a missing allele, `gt_string()` is a reconstruction with one phasing flag ([#256](https://github.com/genogrove/docs/pull/256))
- GFF/GTF C++ examples in `guide/grove/loading_data.md` and `guide/examples.md` kept 1-based coordinates; they now convert to the grove's 0-based closed keys (`start - 1`, `end - 1`) like every other conversion in the docs ([#255](https://github.com/genogrove/docs/pull/255))
- I/O guide: a malformed first record is skipped under `skip_invalid_lines` (the old Python tab said it always raised); skipped records are silent, so the in-loop `get_error_message()` logging example was removed; BAM/FASTA throw on truncated records as well as I/O errors; the empty-file guarantee is scoped to BED/GFF; `vcf_info_value` integers are `std::vector<int32_t>` ([#255](https://github.com/genogrove/docs/pull/255))

## 2026-10-26

### Added
- Added `tools/check_tab_parity.py`, run by `make html` via the new `check-tabs` target: fails the build if any guide `tab-set` lacks a C++ or a Python tab, or if a page converted to the per-section layout has a heading inside a tab ([#253](https://github.com/genogrove/docs/pull/253))
- Documented `isec --hops <N|all>` / `--direction out|in|both` in `cli.md` with a new "Following index links" subsection (reached-row output format, per-query dedup with minimum hop count, errors and the `--in-place` warning), and the `idx --links` `Added N graph edges` line ([#243](https://github.com/genogrove/docs/pull/243), closes [#231](https://github.com/genogrove/docs/issues/231))
- Documented reverse graph traversal — `get_in_neighbors`, `get_in_edges`, `get_in_edge_list`, `get_in_neighbors_if`, `in_degree` — on `grove` / `graph_overlay` (C++ and Python) in `guide/grove/graph.md` and `guide/grove/graph_manipulation.md`, and on `grove_view` / `GroveView` together with `out_degree` / `in_degree` in `guide/serialization.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#219](https://github.com/genogrove/docs/issues/219), closes [#221](https://github.com/genogrove/docs/issues/221))
- Documented `graph_overlay::find_edge` / `edge_end` / `edge_iterator` (reached via `grove::graph()`) in `guide/grove/graph_manipulation.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#224](https://github.com/genogrove/docs/issues/224))
- Added a "Format Versions and Compatibility" section to `guide/serialization.md` (0.1 / 0.2 / 0.3 table, no-back-compat policy, pre-v0.25.6 unsorted-insert regenerate advisory); "How It Works" is now restricted to the on-disk mechanics ([#243](https://github.com/genogrove/docs/pull/243), closes [#217](https://github.com/genogrove/docs/issues/217))
- Documented `node::get_subtree_max()` / `refresh_subtree_max()` / `refresh_subtree_max_recursive()` and the const / non-const navigation getter pairs in `reference/cpp/structure.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#215](https://github.com/genogrove/docs/issues/215), closes [#241](https://github.com/genogrove/docs/issues/241))
- Documented `std::hash` for `genomic_coordinate`, `numeric` and `kmer` (not part of `key_type_base`; satisfies `registry_value`) in `reference/cpp/data_type.md`, `guide/data_types.md`, `guide/data_types/registry.md` and `guide/grove/grove.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#239](https://github.com/genogrove/docs/issues/239))
- Documented the Python `Key` value-based `==` / `<` / `>` / `hash()` / `repr()` in `guide/data_types/key.md` and `guide/grove/grove.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#226](https://github.com/genogrove/docs/issues/226))
- Documented the pygenogrove streaming-reader concurrency guard (`RuntimeError` on a concurrent call) and the shared-`FastaIndex` contract (`fetch` serialized per handle) in `guide/thread_safety.md` and `guide/performance.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#227](https://github.com/genogrove/docs/issues/227), closes [#236](https://github.com/genogrove/docs/issues/236))
- Documented `BamReader.get_header()` / `get_reference_names()` in the Python tab of `guide/io.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#229](https://github.com/genogrove/docs/issues/229))
- Noted that `Grove` / `Registry` JSON payloads and edge metadata must be finite (NaN / Infinity raise `ValueError`) in `guide/grove/grove.md`, `guide/grove/graph.md` and `guide/data_types/registry.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#225](https://github.com/genogrove/docs/issues/225))
- Documented `pygenogrove.Numeric`'s 32-bit range and `TypeError` on overflow in `guide/data_types.md` ([#243](https://github.com/genogrove/docs/pull/243), closes [#238](https://github.com/genogrove/docs/issues/238))

### Changed
- Replaced `guide/grove/graph.md` and `guide/grove/graph_manipulation.md` with `guide/graph/index.md`, `building.md`, `navigating.md` and `editing.md` in the per-section tab layout: one motivating exon-chain example, a C++ ↔ Python method table, and an explicit counterpart tab for previously one-language-only material (`find_edge`, labelled-edge methods, predicate rules); `guide/graph/index` is now a top-level user-guide entry and links in `serialization.md`, `grove/loading_data.md` and `grove/index.md` were repointed ([#254](https://github.com/genogrove/docs/pull/254), closes [#250](https://github.com/genogrove/docs/issues/250))
- Split `guide/grove/grove.md` into `guide/grove/index.md`, `inserting.md`, `querying.md`, `removing.md` and `custom_key_types.md`, switching to the per-section tab layout (`##` heading outside the tabs, one C++/Python `tab-set` per section) so both languages mirror the same sections; one-language-only content (dataless groves, custom key types, index listing) now has an explicit counterpart tab, and inbound links in `user_guide.md`, `loading_data.md`, `graph.md` and `reference/python/grove.md` were repointed ([#253](https://github.com/genogrove/docs/pull/253), closes [#247](https://github.com/genogrove/docs/issues/247), refs [#245](https://github.com/genogrove/docs/issues/245), refs [#248](https://github.com/genogrove/docs/issues/248))
- `user_guide.md`: prerequisites point at the installation page and separate C++ from Python (wheel) needs; dead "project wiki" bullet removed; toctree reordered to installation → grove → examples → io → data types → serialization → performance → thread safety with a "start here" paragraph ([#252](https://github.com/genogrove/docs/pull/252), refs [#245](https://github.com/genogrove/docs/issues/245))
- `guide/grove/grove.md`: C++ warning that `gst::sorted` / `bulk` on a non-empty index are unchecked preconditions whose misuse silently corrupts `intersect()` results; one-line `order` recommendation; Python "Which grove should I use?" paragraph ([#252](https://github.com/genogrove/docs/pull/252), refs [#247](https://github.com/genogrove/docs/issues/247), refs [#248](https://github.com/genogrove/docs/issues/248))
- `guide/data_types.md`: `interval` stated as 0-based closed with the BED/GFF conversion rule and `interval` vs `genomic_coordinate` guidance; `guide/serialization.md`: file extension is a convention ([#252](https://github.com/genogrove/docs/pull/252), refs [#248](https://github.com/genogrove/docs/issues/248))
- Bumped the documented genogrove version to 0.26.4 (`source/conf.py` `release` + `README.md` badge + `cli.md` `--version` example) and pygenogrove to 0.9.2 (`source/conf.py` `pygenogrove_release` + `source/requirements.txt` pin) ([#243](https://github.com/genogrove/docs/pull/243), closes [#242](https://github.com/genogrove/docs/issues/242), closes [#235](https://github.com/genogrove/docs/issues/235), closes [#232](https://github.com/genogrove/docs/issues/232), closes [#223](https://github.com/genogrove/docs/issues/223), closes [#220](https://github.com/genogrove/docs/issues/220), closes [#216](https://github.com/genogrove/docs/issues/216))
- `cli.md`: `isec` now rejects `-t` together with `-i` and `-k` together with `-i` (no more `-i` precedence) ([#243](https://github.com/genogrove/docs/pull/243), closes [#233](https://github.com/genogrove/docs/issues/233))
- `guide/io.md`: `filetype_detector::detect_filetype` / `FiletypeDetector.detect_filetype` are static — examples call them on the class ([#243](https://github.com/genogrove/docs/pull/243), closes [#234](https://github.com/genogrove/docs/issues/234))
- `guide/grove/grove.md`, `reference/cpp/structure.md`: `grove` / `node` template heads are constrained on `key_type_base`; noted where the diagnostic now surfaces for a non-conforming custom key type ([#243](https://github.com/genogrove/docs/pull/243), closes [#240](https://github.com/genogrove/docs/issues/240))
- `guide/thread_safety.md`, `guide/performance.md`: corrected the pygenogrove GIL policy — `intersect`, non-predicate `flanking`, `remove_key`, `compact`, `Registry.serialize` / `deserialize` and `GroveView.open` release the GIL; dropped the claim that the GIL prevents corrupting a shared `Grove` ([#243](https://github.com/genogrove/docs/pull/243), closes [#228](https://github.com/genogrove/docs/issues/228))
- `guide/installation.md`: pygenogrove wheels cover Python 3.10–3.14; `.readthedocs.yaml` wheel-range note refreshed ([#243](https://github.com/genogrove/docs/pull/243), closes [#237](https://github.com/genogrove/docs/issues/237))

### Fixed
- Graph guide (Python tabs): `add_edge` and the other graph methods raise `TypeError` on `None`, not `ValueError`; the intron and distance examples use the closed-interval gap `start - end - 1` and skip overlapping intervals; `get_edge_list` / `get_in_edge_list` are documented as available on `void`-edge groves; `remove_edges_from` / `remove_edges_to` are O(degree of the key), not O(out-degree) / O(in-degree) ([#254](https://github.com/genogrove/docs/pull/254))
- `guide/installation.md`: the "Verify Installation" compile command had no include path or libraries and could not work; it and "Manual Integration" now pass `-I`, `-L`, `-lgenogrove -lhts -lz` (`-lpthread` on Linux), and the page states that genogrove is a compiled library whose `genogrove::genogrove` target carries htslib/zlib. Python tab: wheels bundle genogrove + htslib, verify snippet added, version strings refreshed ([#252](https://github.com/genogrove/docs/pull/252), closes [#244](https://github.com/genogrove/docs/issues/244))
- `guide/io.md`, `guide/performance.md`: the readers decompress plain and gzip/BGZF only; BZIP2 / XZ / ZSTD / LZ4 are detector-only, and the ZSTD / LZ4 reader examples are replaced by a "Use BGZF" note ([#252](https://github.com/genogrove/docs/pull/252), closes [#246](https://github.com/genogrove/docs/issues/246))
- `guide/grove/graph_manipulation.md`: `get_edge_list` / `get_in_edge_list` return `std::vector<edge>` by value (the `auto&` binding no longer compiles), `edge` has a `source` field, `remove_edges_to` is O(in-degree) rather than O(E); the key-resolving accessors throw `std::invalid_argument` on null while the metadata-only ones return empty; the distance-filter example now shows the metadata being stored on the edge ([#243](https://github.com/genogrove/docs/pull/243), closes [#222](https://github.com/genogrove/docs/issues/222))
- `guide/serialization.md`, `reference/cpp/structure.md`: all "format 0.2" references updated to 0.3, the on-disk layout list now reflects per-key outgoing + incoming edge lists, and the incorrect claim that `graph_overlay::get_edge_list` returns empty on null was removed ([#243](https://github.com/genogrove/docs/pull/243))
- `guide/grove/graph.md`: the `add_edge` requirements no longer say duplicate-edge behavior "depends on the implementation"; "adjacency list / map" wording dropped across the graph, grove and thread-safety pages ([#243](https://github.com/genogrove/docs/pull/243))

## 2026-07-23

### Added
- Documented the new C++ `grove_view` accessors in the partial-reader section of `guide/serialization.md`: `get_edge_list` (targets paired with edge metadata; throws on a null source, unlike `graph_overlay::get_edge_list`), `get_order` / `get_index_names` (read-side introspection), and the previously-C++-undocumented `get_edges` / `get_neighbors_if` ([#214](https://github.com/genogrove/docs/pull/214), closes [#209](https://github.com/genogrove/docs/issues/209), closes [#211](https://github.com/genogrove/docs/issues/211))
- Documented the new Python `GroveView` methods in `guide/serialization.md`: `flanking` (pygenogrove 0.7.2) and `get_edge_list` / `get_order` / `get_index_names` (pygenogrove 0.7.3) ([#214](https://github.com/genogrove/docs/pull/214))

### Changed
- Corrected the `registry` thread-safety contract in `guide/data_types/registry.md` and `guide/thread_safety.md`: the unlocked fast paths (`get`/`contains`/`size`/`empty`) are a data race (undefined behavior) when overlapping a concurrent writer, not "best-effort snapshots"; also clarified that `deserialize()` does its I/O outside the lock and locks only for the final commit ([#214](https://github.com/genogrove/docs/pull/214), closes [#212](https://github.com/genogrove/docs/issues/212))
- Bumped the documented genogrove version to 0.25.5 (`source/conf.py` `release` + `README.md` badge + `cli.md` `--version` example), following the upstream v0.25.5 release (closes [#213](https://github.com/genogrove/docs/issues/213), closes [#210](https://github.com/genogrove/docs/issues/210))
- Bumped the documented pygenogrove version to 0.7.3 (`source/conf.py` `pygenogrove_release` + `source/requirements.txt` pin) ([#214](https://github.com/genogrove/docs/pull/214))

## 2026-07-19

### Added
- Documented `grove_view::flanking` (plain and predicate overloads, with the predicate applied at leaf candidates only) in the partial-reader section of `guide/serialization.md` ([#207](https://github.com/genogrove/docs/pull/207), closes [#201](https://github.com/genogrove/docs/issues/201))
- Added a **Global options** section to `cli.md` documenting `-v, --version` and the clean invalid-argument exit (error on stderr, exit 1) ([#207](https://github.com/genogrove/docs/pull/207), closes [#204](https://github.com/genogrove/docs/issues/204))
- Added a thread-safety guide page (`guide/thread_safety.md`) documenting the actual concurrency contract: `grove`/`graph_overlay` carry no locks (not thread-safe for concurrent mutation, no per-chromosome locking; concurrent reads of a frozen grove are safe), the `registry`'s single global mutex, one `grove_view` per thread, and the pygenogrove GIL release/hold behavior plus the `FastaIndex` `fai_load` lock ([#208](https://github.com/genogrove/docs/pull/208), closes [#15](https://github.com/genogrove/docs/issues/15))

### Changed
- Clarified BED/GFF reader error semantics in `guide/io.md`: `skip_invalid_lines` now covers a malformed first record, and `get_error_message()` is populated on a mid-stream BGZF/tabix I/O error ([#207](https://github.com/genogrove/docs/pull/207), closes [#202](https://github.com/genogrove/docs/issues/202))

## 2026-07-16

### Changed
- Bumped the documented genogrove version to 0.25.3 (`source/conf.py` `release` + `README.md` badge), following the upstream v0.25.3 release (closes [#203](https://github.com/genogrove/docs/issues/203))

### Fixed
- Fixed two broken code examples: `source/index.md` passed `entry.name` (a `std::optional<std::string>`) directly into `grove<interval, std::string>` — now `entry.name.value_or("unnamed")`; `guide/performance.md` used the removed `pg.Interval` type — now `pg.GenomicCoordinate('+', ...)`, matching the universal `Grove`'s key type ([#206](https://github.com/genogrove/docs/pull/206), closes [#205](https://github.com/genogrove/docs/issues/205))

## 2026-07-14

### Changed
- Bumped the documented genogrove version to 0.25.2 (`source/conf.py` `release` + `README.md` badge), following the upstream v0.25.2 release (`4d631e7`, closes [#198](https://github.com/genogrove/docs/issues/198))

### Added
- Documented the pygenogrove `GroveView` edge-payload accessors `get_edges(source)` and `get_neighbors_if(source, predicate)` in the Python tab of `guide/serialization.md`: their query-only read-from-paged-in-block semantics, the `None` payload for unlabelled edges (with a guarded predicate example), and the gating to edge-carrying views (`GroveView` / `NumericGroveView` / `KmerGroveView`, not the void-edge `BedGroveView` / `GffGroveView`) ([#200](https://github.com/genogrove/docs/pull/200), closes [#199](https://github.com/genogrove/docs/issues/199))

## 2026-07-11

### Added
- Documented the pygenogrove `GroveView` partial/random-access reader in the Python tab of `guide/serialization.md`: the per-flavour view classes (`GroveView` / `NumericGroveView` / `KmerGroveView` / `BedGroveView` / `GffGroveView`), a worked `open` → `intersect` → `get_neighbors` → block-counter example, the query-only surface with error behaviour, and the not-thread-safe (one-view-per-thread) + Key-lifetime caveats ([#195](https://github.com/genogrove/docs/pull/195), closes [#194](https://github.com/genogrove/docs/issues/194))
- Added autodoc entries for the five `*GroveView` classes to the Python API reference (`reference/python/grove.md`, `reference/python/typed_groves.md`) ([#195](https://github.com/genogrove/docs/pull/195))

### Changed
- Bumped the `pygenogrove` pin to 0.7.0 (`source/requirements.txt` + `conf.py` `pygenogrove_release`) — the release that ships `GroveView` (pygenogrove [#57](https://github.com/genogrove/pygenogrove/pull/57)) with a cp312 wheel for the Read the Docs Python 3.12 build ([#195](https://github.com/genogrove/docs/pull/195))
- Removed the grove definition duplicated inside the C++ tab of `guide/grove/grove.md` — the shared intro above the tab-set already states it ([#195](https://github.com/genogrove/docs/pull/195))

## 2026-07-10

### Added
- Documented VCF/BCF as an `isec` query format in `cli.md`: query-only support (`-q`), `.bcf` recognized by extension, the BED-equivalent `interval(POS-1, POS-1 + len(REF) - 1)` coordinate mapping, the cross-type query/target-payload rows, and the `INFO/END`-not-honored structural-variant limitation ([#193](https://github.com/genogrove/docs/pull/193), closes [#192](https://github.com/genogrove/docs/issues/192))

## 2026-07-09

### Added
- Added a `grove_view` autodoc stub to the C++ structure reference (`reference/cpp/structure.md`), now that the `repos/genogrove` build clone is at v0.25.1 — completes the reader documentation from [#183](https://github.com/genogrove/docs/issues/183) ([#191](https://github.com/genogrove/docs/pull/191))
- Documented `idx --gff-name-tag` — GFF/GTF support for `--links` — in `cli.md`: the required identifying-attribute rule, the uniqueness/missing-attribute errors, and the BED-ignores-it behavior ([#190](https://github.com/genogrove/docs/pull/190), closes [#185](https://github.com/genogrove/docs/issues/185))
- Documented the optional 3rd `idx --links` TSV column (per-edge metadata) in `cli.md`: raw-string storage, the 1/4+/empty-column rejection rules, and metadata-in-dedup-key → parallel edges ([#190](https://github.com/genogrove/docs/pull/190), closes [#186](https://github.com/genogrove/docs/issues/186))
- Documented `isec --in-place` in `cli.md`: the partial-read flag, its `-i` requirement, and the eager-vs-in-place trade-off ([#190](https://github.com/genogrove/docs/pull/190), closes [#184](https://github.com/genogrove/docs/issues/184))
- Documented the `grove_view` partial/random-access reader in `guide/serialization.md`: `open(path, data_offset)`, `intersect`/`get_neighbors`, introspection, and the non-copyable/non-movable + non-evicting-cache semantics ([#190](https://github.com/genogrove/docs/pull/190), closes [#183](https://github.com/genogrove/docs/issues/183))

### Changed
- Documented cross-type `intersect` (BED↔GFF) in `cli.md`: the four-combination table, the output-follows-target-payload rule, the BED/GFF → common 0-based-inclusive coordinate normalization, and the regenerate-GFF-indexes consequence ([#190](https://github.com/genogrove/docs/pull/190), closes [#187](https://github.com/genogrove/docs/issues/187))
- Documented the block-structured `.gg` serialization (format 0.2) in `guide/serialization.md`: `format_minor` 1 → 2, the no-back-compat/regenerate-index requirement, non-seekable-source deserialization, and the CLI `std::string` edge-metadata format change (replacing the stale "source must be seekable" section) ([#190](https://github.com/genogrove/docs/pull/190), closes [#182](https://github.com/genogrove/docs/issues/182))
- Bumped docs version to 0.25.1 in `conf.py` and the README badge ([776f721](https://github.com/genogrove/docs/commit/776f721), closes [#188](https://github.com/genogrove/docs/issues/188), closes [#189](https://github.com/genogrove/docs/issues/189))

## 2026-07-01

### Changed
- Bumped the `pygenogrove` pin to 0.6.3 (`source/requirements.txt` + `conf.py` tab label) so autodoc builds the Python reference from the release that adds the `region=` random-access keyword

### Added
- Documented the pygenogrove `region=` keyword on `BedReader`/`GffReader`/`VcfReader` in the Python I/O tab of `guide/io.md` — a new Region-Based Random Access section mirroring the C++ side (#179): 1-based-inclusive tabix coordinate convention vs each reader's native system, bgzip+tabix/CSI index requirement with `bgzip`/`tabix`/`bcftools` recipes, `RuntimeError`-at-construction contract, empty-region streaming fallback, and O(region) framing; plus `region=""` added to the three reader signatures ([#181](https://github.com/genogrove/docs/pull/181), closes [#180](https://github.com/genogrove/docs/issues/180))

## 2026-06-30

### Added
- Documented region-based random access for the BED/GFF/VCF readers (the `region` tabix-string option) in `guide/io.md` — coordinate convention (1-based inclusive), bgzip+tabix/CSI index requirements with `bgzip`/`tabix`/`bcftools index` recipes, `std::runtime_error` cases, empty-region streaming fallback, and O(region) performance — plus a `tabix_reader` autodoc stub in `reference/cpp/io.md` ([#179](https://github.com/genogrove/docs/pull/179), closes [#177](https://github.com/genogrove/docs/issues/177))

## 2026-06-29

### Changed
- Bumped docs version to 0.24.8 in `conf.py` and the README badge ([8646978](https://github.com/genogrove/docs/commit/8646978), closes [#178](https://github.com/genogrove/docs/issues/178))

## 2026-06-27

### Changed
- Bumped the `pygenogrove` pin to 0.6.2 (`source/requirements.txt` + `conf.py` tab label) to pick up wheel 313 ([a3b89a4](https://github.com/genogrove/docs/commit/a3b89a4))
- Dropped the C++ `release` from the navbar title (`html_title = "genogrove"`) — genogrove and pygenogrove version independently and each guide tab is already version-stamped, so the global one was redundant and misleading ([#176](https://github.com/genogrove/docs/pull/176))

## 2026-06-26

### Added
- Documented the genogrove v0.24.7 public API surface in one batch ([#172](https://github.com/genogrove/docs/pull/172)): the C++ `vcf_reader` / `vcf_entry` / `sample_genotype` / `vcf_reader_options` + value types in `guide/io.md` with autodoc stubs in `reference/cpp/io.md` (closes [#161](https://github.com/genogrove/docs/issues/161)); the node-less `grove_to_sif(std::ostream&)` whole-grove SIF export in `guide/serialization.md` (closes [#162](https://github.com/genogrove/docs/issues/162)); the 12-byte `.gg` file header (`gg_header` / `gg_payload_type`) layout + re-index note (closes [#142](https://github.com/genogrove/docs/issues/142)); `idx`/`isec` GFF/GTF dispatch, `.gg` `payload_type`, and the cross-type-query restriction in `cli.md` (closes [#143](https://github.com/genogrove/docs/issues/143)); `idx -l/--links` TSV format, constraints, and a worked example (closes [#145](https://github.com/genogrove/docs/issues/145)); dataless `grove<key_type>` (`data_type = void`) in `guide/grove/grove.md` (closes [#146](https://github.com/genogrove/docs/issues/146)); and the `add_edge` no-deduplication / parallel-edge behavior in `guide/grove/graph.md` (closes [#144](https://github.com/genogrove/docs/issues/144))

### Changed
- Bumped the `pygenogrove` pin to 0.6.0 (`source/requirements.txt` + `conf.py` tab label) so autodoc builds the Python reference from the surface the guide already documents — `Numeric`/`Kmer` + `NumericGrove`/`KmerGrove`, `VcfReader`/`VcfEntry`, `to_sif`, and the `StringRegistry → Registry` rename (the pin had lagged at 0.5.0, which lacked those classes) ([#175](https://github.com/genogrove/docs/pull/175))
- Synced the guide's per-topic C++/Python language tabs (`:sync:` keys) so a reader's language choice persists across all pages, and stamped each tab label with the version it reflects (**C++ · genogrove 0.24.7** / **Python · pygenogrove 0.5.0**, sourced centrally from `conf.py`); added a User Guide index note explaining the two version tracks ([#174](https://github.com/genogrove/docs/pull/174))
- Bumped docs version to 0.24.7 in `conf.py` and the README badge ([dbb3386](https://github.com/genogrove/docs/commit/dbb3386), [41dfdce](https://github.com/genogrove/docs/commit/41dfdce), closes [#163](https://github.com/genogrove/docs/issues/163))
- Restructured the Python docs: split tutorial-style content out of **API Reference** into per-topic C++/Python tabs under `guide/**` (`sphinx_design` tab-sets), and made `reference/python/*` autodoc-generated from the compiled `pygenogrove` module; wired `conf.py` autodoc with a guard that omits the Python reference when the module is not importable. Folded in the outstanding pygenogrove doc fixes: `Registry` rename + two-arg `intern(key, payload)`/JSON payloads, `Numeric`/`Kmer` point keys + `NumericGrove`/`KmerGrove`, threading & GIL notes, the predicate-callback contract, `Grove.to_sif(path)` export, and `VcfReader`/`VcfEntry`/`SampleGenotype` ([#171](https://github.com/genogrove/docs/pull/171), closes [#165](https://github.com/genogrove/docs/issues/165), closes [#166](https://github.com/genogrove/docs/issues/166), closes [#167](https://github.com/genogrove/docs/issues/167), closes [#168](https://github.com/genogrove/docs/issues/168), closes [#169](https://github.com/genogrove/docs/issues/169), closes [#170](https://github.com/genogrove/docs/issues/170))
- Bumped the `repos/genogrove` clone to upstream `1af9e79` to pick up the Doxygen header-comment fixes ([genogrove#455](https://github.com/genogrove/genogrove/pull/455), closes [genogrove#454](https://github.com/genogrove/genogrove/issues/454)), clearing the `@HD`/`#CHROM`/`grove_insert @param` warnings from the docs build
- Pinned `pygenogrove==0.5.0` in `source/requirements.txt` so autodoc builds against the documented API surface instead of drifting to the latest PyPI release ([#171](https://github.com/genogrove/docs/pull/171))
- Dropped the unused `pygenogrove` clone from `.readthedocs.yaml` `pre_build` — `Doxyfile` only scans `repos/genogrove/include` and the Python reference comes from the pinned PyPI wheel ([#171](https://github.com/genogrove/docs/pull/171))

### Fixed
- Pinned the Read the Docs build to Python 3.12 in `.readthedocs.yaml` so `pygenogrove` installs from its prebuilt wheel — pygenogrove ships cp39–cp312 wheels only, so on Python 3.13 pip fell back to the sdist and failed compiling from source (no htslib in the RTD env), breaking the build at the pip step ([#173](https://github.com/genogrove/docs/pull/173))
- Corrected the `Numeric` constructor signature in `guide/data_types.md` (stray `GenomicCoordinate ->` copy-paste artifact) ([#171](https://github.com/genogrove/docs/pull/171))

## 2026-06-13

### Added
- Documented the **pygenogrove** Python API (current v0.5.0 surface, reflecting the 0.4.0+ genomics-first redesign), replacing the "coming soon" placeholder with a 7-page reference under `reference/python/`: `coordinates.md` (strand-aware `GenomicCoordinate` key, `*` wildcard vs `.` unstranded, sort order), `grove.md` (universal JSON `Grove`, predicate-filtered `flanking`, `remove_key`/`compact` + vertex/storage counts, serialization), `graph.md` (graph overlay, external keys, labelled edges, edge cleanup/bulk linking), `typed_groves.md` (`BedGrove`/`GffGrove` + `BedEntry`/`GffEntry`, entry-deriving and fast-path bulk inserts), `io.md` (`BedReader`/`GffReader`/`BamReader`/`FastaReader`, `FastaIndex`, `FiletypeDetector`), `registry.md` (`StringRegistry`), and `index.md` (overview, install, `__version__`/`__genogrove_version__`, coordinate-systems table); also dropped the "coming soon" framing for the Python library in `reference/index.md` ([#164](https://github.com/genogrove/docs/pull/164), closes [#148](https://github.com/genogrove/docs/issues/148), closes [#149](https://github.com/genogrove/docs/issues/149), closes [#150](https://github.com/genogrove/docs/issues/150), closes [#151](https://github.com/genogrove/docs/issues/151), closes [#152](https://github.com/genogrove/docs/issues/152), closes [#153](https://github.com/genogrove/docs/issues/153), closes [#154](https://github.com/genogrove/docs/issues/154), closes [#155](https://github.com/genogrove/docs/issues/155), closes [#156](https://github.com/genogrove/docs/issues/156), closes [#157](https://github.com/genogrove/docs/issues/157), closes [#158](https://github.com/genogrove/docs/issues/158), closes [#159](https://github.com/genogrove/docs/issues/159), closes [#160](https://github.com/genogrove/docs/issues/160))

## 2026-05-23

### Changed
- Reverted the const-pointer wording for `query_result::get_keys()` and `flanking_query_result::get_predecessor()`/`get_successor()` in `guide/grove/grove.md` to match the v0.24.5 library revert ([genogrove#436](https://github.com/genogrove/genogrove/pull/436)); dropped the `const_cast` workaround in the `remove_key` example added in [#138](https://github.com/genogrove/docs/pull/138), switched result iteration to `auto*`, and replaced the "const-pointer guarantee" section with a `warning` block noting that `key::set_value()`-corruption discipline is convention-enforced (same risk exists via `insert_data()`), not API-enforced ([#141](https://github.com/genogrove/docs/pull/141), closes [#139](https://github.com/genogrove/docs/issues/139))
- Bumped version to 0.24.5 in `conf.py` and README badge ([ce90e61](https://github.com/genogrove/docs/commit/ce90e61), closes [#140](https://github.com/genogrove/docs/issues/140))

## 2026-05-22

### Added
- Documented the `idx` CLI subcommand (implemented as of genogrove v0.24.3) — usage, options (`-o`, `-k`, `-s`, `-t`), examples, and the BED-only-input note — replacing the previous "not yet implemented" admonition ([#138](https://github.com/genogrove/docs/pull/138), closes [#131](https://github.com/genogrove/docs/issues/131))
- Documented the new `isec -i/--indexfile` option for searching a prebuilt `.gg` index; clarified that `-t` and `-i` are alternatives (at least one required, `-i` takes precedence) and added an index-then-search workflow example ([#138](https://github.com/genogrove/docs/pull/138), closes [#132](https://github.com/genogrove/docs/issues/132))
- Noted that `gio::bed_entry` (with nested `gio::block_info`) is a serializable grove payload in `serialization.md` — `grove<gdt::interval, gio::bed_entry>` can be persisted directly, and the `.gg` files produced by the `idx` CLI subcommand are this form ([#138](https://github.com/genogrove/docs/pull/138), closes [#130](https://github.com/genogrove/docs/issues/130))

### Changed
- Broadened `fasta_index` exception note in `io.md`: all lookup methods (`fetch`, `sequence_name`, `sequence_length`) throw `std::out_of_range` on missing/invalid inputs; `fetch` additionally throws it on invalid regions (`start >= end`, or exceeding htslib's coordinate limit); `std::runtime_error` is reserved for an actual htslib fetch failure ([#138](https://github.com/genogrove/docs/pull/138), closes [#129](https://github.com/genogrove/docs/issues/129))
- Bumped version to 0.24.4 in `conf.py` and README badge ([7f24f69](https://github.com/genogrove/docs/commit/7f24f69), closes [#128](https://github.com/genogrove/docs/issues/128), closes [#133](https://github.com/genogrove/docs/issues/133), closes [#134](https://github.com/genogrove/docs/issues/134))

### Fixed
- Corrected the native grove file extension from `.ggx` to `.gg` in `serialization.md` and `registry.md`, and added the missing built-in key types `numeric` and `kmer` to the `index.md` feature list ([#138](https://github.com/genogrove/docs/pull/138), closes [#136](https://github.com/genogrove/docs/issues/136))
- Corrected installation guide: CMake minimum version is 3.14 (not 3.15) per `CMakeLists.txt`; sanitizer CMake option is `ENABLE_SANITIZER` (singular), not the silently-ignored `ENABLE_SANITIZERS` ([#138](https://github.com/genogrove/docs/pull/138), closes [#137](https://github.com/genogrove/docs/issues/137))
- Suppressed Sphinx's `cpp.duplicate_declaration` warning for C++20 `requires`-clause overloads with identical visible signatures — the v0.24.4 `key<T, void>` default constructor collides with the existing `key<T, D>` default constructor under Breathe ([#138](https://github.com/genogrove/docs/pull/138))

### Issues filed
- [#135](https://github.com/genogrove/docs/issues/135) — `graph.md` examples that feed query-result keys into `add_edge`/`link_if` fail to compile because `query_result::get_keys()` returns `const key*`; closed in favour of upstream library issue [genogrove/genogrove#435](https://github.com/genogrove/genogrove/issues/435) (revert `query_result` to non-const pointers)

## 2026-05-18

### Added
- New "Tagged Singletons" and "Storing Richer Payloads" sections in `registry.md` covering the `Tag` phantom parameter and the new `Payload` parameter + `intern(key, payload)` two-arg overload with first-write-wins semantics ([#127](https://github.com/genogrove/docs/pull/127), closes [#113](https://github.com/genogrove/docs/issues/113), closes [#124](https://github.com/genogrove/docs/issues/124))
- New "Serialization and Deserialization" subsection in `registry.md` documenting the strong exception guarantee, count validation, duplicate-key rejection, and concurrency note for `registry::deserialize` ([#127](https://github.com/genogrove/docs/pull/127), closes [#120](https://github.com/genogrove/docs/issues/120))
- New "Reclaiming removed-key storage (`compact`)" section in `grove.md` covering `compact()` and `key_storage_size()`, pointer-invalidation rules, and external-keys-unaffected guarantee ([#127](https://github.com/genogrove/docs/pull/127), closes [#116](https://github.com/genogrove/docs/issues/116))
- New "Source Stream Must Be Seekable for Concatenated Payloads" section in `serialization.md` for the `grove::deserialize` non-seekable-source error and `stringstream` workaround ([#127](https://github.com/genogrove/docs/pull/127), closes [#119](https://github.com/genogrove/docs/issues/119))
- New "Iterator Equality Contract" section in `io.md` documenting position-aware equality on `file_reader_iterator` ([#127](https://github.com/genogrove/docs/pull/127), closes [#118](https://github.com/genogrove/docs/issues/118))
- Documented `sam_entry::consumes_reference()` and the zero-ref-consuming CIGAR semantics on `start`/`end`; added recommended insertion pattern gated on `consumes_reference()` ([#127](https://github.com/genogrove/docs/pull/127), closes [#117](https://github.com/genogrove/docs/issues/117))

### Changed
- Rewrote `key<>` comparison section: value-only semantics, added `operator<` / `operator>`, fixed the now-incorrect `kd1 == kd3` example, noted that `<=`/`>=` are not auto-generated ([#127](https://github.com/genogrove/docs/pull/127), closes [#122](https://github.com/genogrove/docs/issues/122))
- Documented const-pointer return contract and `key_type_base` concept constraint on `query_result` / `flanking_query_result`; switched query iteration examples to `const auto*` ([#127](https://github.com/genogrove/docs/pull/127), closes [#121](https://github.com/genogrove/docs/issues/121))
- Updated read-only graph_overlay accessor signatures (`has_edge`, `get_edges`, `get_edge_list`, `get_neighbors`, `get_neighbors_if`, `out_degree`) to `const key*`; noted that `serialize()` works on a `const grove&` ([#127](https://github.com/genogrove/docs/pull/127), closes [#115](https://github.com/genogrove/docs/issues/115))
- Tightened `bam_reader` docs: `read_next()` now throws on truncated auxiliary data (not just I/O errors) ([#127](https://github.com/genogrove/docs/pull/127), closes [#114](https://github.com/genogrove/docs/issues/114))
- Marked the CLI `idx` subcommand as "not yet implemented" and removed the examples that would fail at runtime ([#127](https://github.com/genogrove/docs/pull/127), closes [#126](https://github.com/genogrove/docs/issues/126))
- Bumped version to 0.24.1 in `conf.py` and README badge ([#127](https://github.com/genogrove/docs/pull/127), closes [#125](https://github.com/genogrove/docs/issues/125), closes [#123](https://github.com/genogrove/docs/issues/123))

### Issues filed
- [#126](https://github.com/genogrove/docs/issues/126) — `cli.md` documented `idx` subcommand as working, but implementation throws "not yet implemented" (resolved in this release)

## 2026-05-15

### Changed
- Rewrote `registry` guide around the new dedup-on-insert API (`intern()`, `find()`, `registry_value` concept with custom-type `std::hash` example, thread-safety section); dropped the removed mutable `get()` example and updated `register_data()` → `intern()` in the serialization combined-persistence example ([#112](https://github.com/genogrove/docs/pull/112), closes [#108](https://github.com/genogrove/docs/issues/108))
- Bumped version to 0.23.0 in `conf.py` and README badge ([b89d818](https://github.com/genogrove/docs/commit/b89d818), closes [#109](https://github.com/genogrove/docs/issues/109))

### Fixed
- Corrected project license in `source/index.md` and the README badge: MIT → GPL-3.0-or-later, matching upstream `LICENSE` and SPDX headers ([#112](https://github.com/genogrove/docs/pull/112), closes [#110](https://github.com/genogrove/docs/issues/110))
- Fixed `performance.md`: replaced the nonexistent `gst::unsorted` tag with the correct no-tag `insert_data()` overload, and moved graph edges + external keys out of the "Not saved" list since `grove::serialize()` now persists them ([#112](https://github.com/genogrove/docs/pull/112), closes [#111](https://github.com/genogrove/docs/issues/111))

## 2026-05-08

### Added
- Documented `grove::flanking()` predecessor/successor query API and `flanking_query_result`, including the predicate-filtered overload, the interval-vs-scalar selection rule, and a Doxygen reference stub ([#107](https://github.com/genogrove/docs/pull/107), closes [#103](https://github.com/genogrove/docs/issues/103))
- Documented that `bed_reader`/`gff_reader` accept both BGZF and plain gzip transparently via htslib's `bgzf_open()` ([#107](https://github.com/genogrove/docs/pull/107), closes [#104](https://github.com/genogrove/docs/issues/104))
- Documented new zero-record reader behavior: structurally valid but record-less inputs yield an empty iterator instead of throwing; added empty-detection pattern and explicit list of conditions that still raise ([#107](https://github.com/genogrove/docs/pull/107), closes [#105](https://github.com/genogrove/docs/issues/105))

### Changed
- Bumped version to 0.22.0 in `conf.py` and README badge ([#107](https://github.com/genogrove/docs/pull/107), closes [#106](https://github.com/genogrove/docs/issues/106))

## 2026-04-13

### Added
- Documented `grove::remove_key()` with rebalance/root-collapse behaviour and automatic graph edge cleanup ([#102](https://github.com/genogrove/docs/pull/102), closes [#100](https://github.com/genogrove/docs/issues/100))
- Documented bulk edge removal APIs (`remove_edges_from`, `remove_edges_to`, `remove_all_edges`, `remove_edges_if`) in graph manipulation guide ([#102](https://github.com/genogrove/docs/pull/102), closes [#100](https://github.com/genogrove/docs/issues/100))
- Added FASTA/FASTQ I/O section covering streaming `fasta_reader` and indexed random-access `fasta_index`, including GFF→FASTA coordinate example ([#102](https://github.com/genogrove/docs/pull/102), closes [#98](https://github.com/genogrove/docs/issues/98), closes [#99](https://github.com/genogrove/docs/issues/99))
- Added Doxygen directives for `fasta_reader`, `fasta_index`, `fasta_entry`, and `fasta_reader_options` in the C++ I/O reference ([#102](https://github.com/genogrove/docs/pull/102), closes [#99](https://github.com/genogrove/docs/issues/99))

### Changed
- Updated grove constructor docs: minimum order raised from 2 to 3; throws `std::invalid_argument`; dropped removed `fill_factor` parameter and `get_fill_factor`/`set_fill_factor` references ([#102](https://github.com/genogrove/docs/pull/102), closes [#100](https://github.com/genogrove/docs/issues/100), closes [#101](https://github.com/genogrove/docs/issues/101))
- Removed stale `fill_factor` bullet from serialization guide ([#102](https://github.com/genogrove/docs/pull/102), closes [#100](https://github.com/genogrove/docs/issues/100))
- Replaced outdated "BED, GFF/GTF, VCF" feature bullet on the landing page with "BED, GFF/GTF, BAM/SAM, FASTA/FASTQ" ([#102](https://github.com/genogrove/docs/pull/102))
- Bumped version to 0.21.0 in `conf.py` and README badge ([#102](https://github.com/genogrove/docs/pull/102))

### Fixed
- Corrected `fasta_reader` example to use try/catch on `std::runtime_error` instead of a post-loop `get_error_message()` check (reader has no lenient mode; `read_next()` throws on parse/I/O errors) ([#102](https://github.com/genogrove/docs/pull/102))

## 2026-03-30

### Added
- Documented `get_root_nodes()` const-reference return semantics and `set_root_nodes()` privatization in grove guide ([#93](https://github.com/genogrove/docs/pull/93), closes [#85](https://github.com/genogrove/docs/issues/85), closes [#72](https://github.com/genogrove/docs/issues/72), closes [#74](https://github.com/genogrove/docs/issues/74))
- Documented `interval::INVALID_POSITION` and `kmer::BASE_MASK` named constants ([#93](https://github.com/genogrove/docs/pull/93), closes [#87](https://github.com/genogrove/docs/issues/87))
- Documented GTF quoted semicolon handling in attribute values ([#93](https://github.com/genogrove/docs/pull/93), closes [#89](https://github.com/genogrove/docs/issues/89))
- Documented graph overlay edge serialization and breaking format change ([#93](https://github.com/genogrove/docs/pull/93), closes [#92](https://github.com/genogrove/docs/issues/92))

### Changed
- Updated GFF/GTF coordinate semantics to 1-based inclusive (native format); added per-format conversion table in I/O guide and updated all GFF examples ([#93](https://github.com/genogrove/docs/pull/93), closes [#88](https://github.com/genogrove/docs/issues/88))
- Replaced `set_start()`/`set_end()` with `set_range(start, end)` in interval and genomic_coordinate docs; noted `set_strand()` validation ([#93](https://github.com/genogrove/docs/pull/93), closes [#90](https://github.com/genogrove/docs/issues/90))
- Updated bulk insert range concept requirements: `forward_range`+`sized_range` for sorted bulk, `random_access_range`+`sized_range` for unsorted bulk ([#93](https://github.com/genogrove/docs/pull/93), closes [#91](https://github.com/genogrove/docs/issues/91))
- Removed `skip_invalid_records` from `bam_reader_options` documentation ([#93](https://github.com/genogrove/docs/pull/93), closes [#86](https://github.com/genogrove/docs/issues/86))
- Bumped version to 0.19.0 in `conf.py` and README badge ([#97](https://github.com/genogrove/docs/pull/97), closes [#96](https://github.com/genogrove/docs/issues/96))

### Fixed
- Fixed bulk insert examples in `grove.md` and `performance.md` to use single container of pairs instead of non-existent separate-container API ([#97](https://github.com/genogrove/docs/pull/97), closes [#94](https://github.com/genogrove/docs/issues/94))
- Added missing `'*'` wildcard strand to `set_strand()` validation comment in `data_types.md` ([#97](https://github.com/genogrove/docs/pull/97), closes [#95](https://github.com/genogrove/docs/issues/95))

## 2026-03-19

### Added
- Documented node and grove copy/move semantics (non-copyable, move-only) in API reference, grove guide, and serialization guide ([#81](https://github.com/genogrove/docs/pull/81), closes [#71](https://github.com/genogrove/docs/issues/71))

### Changed
- Documented `get_error_message()` contract: reflects most recent record only, cleared each iteration; added Error Message Lifecycle section with correct usage pattern ([#82](https://github.com/genogrove/docs/pull/82), closes [#76](https://github.com/genogrove/docs/issues/76))
- Updated graph guide examples to use `const auto&` for `get_keys()` which now returns by const reference ([#83](https://github.com/genogrove/docs/pull/83), closes [#77](https://github.com/genogrove/docs/issues/77))
- Documented opt-in GTF attribute validation (`validate_gtf` option) with usage examples ([#83](https://github.com/genogrove/docs/pull/83), closes [#78](https://github.com/genogrove/docs/issues/78))
- Bumped version to 0.18.0 in `conf.py` and README badge ([#83](https://github.com/genogrove/docs/pull/83), closes [#79](https://github.com/genogrove/docs/issues/79))

### Fixed
- Fixed wrong parameter types in graph function signatures: `key_type*` → `gdt::key<key_type, data_type>*` in all signature blocks across `graph.md` and `graph_manipulation.md` ([#84](https://github.com/genogrove/docs/pull/84), closes [#80](https://github.com/genogrove/docs/issues/80))
- Renamed `data_registry` → `registry` throughout docs to match library rename; removed stale `index` and `index_registry` API reference sections; updated `registry::get()` to return references instead of pointers ([#81](https://github.com/genogrove/docs/pull/81))

## 2026-03-05

### Changed
- Updated compiler support: GCC 13+, Clang 16+, Apple Clang 15+ ([#60](https://github.com/genogrove/docs/pull/60), closes [#55](https://github.com/genogrove/docs/issues/55), closes [#54](https://github.com/genogrove/docs/issues/54))
- Added try-catch error handling to quick start and all complete examples ([#61](https://github.com/genogrove/docs/pull/61), closes [#38](https://github.com/genogrove/docs/issues/38))
- Updated `aggregate()` to pairwise signature, documented `string_view` adoption and concept constraints ([#62](https://github.com/genogrove/docs/pull/62), closes [#53](https://github.com/genogrove/docs/issues/53), closes [#58](https://github.com/genogrove/docs/issues/58))
- Updated entry structs to use `start`/`end` fields, documented coordinate semantics (readers = half-open, grove = closed) ([#63](https://github.com/genogrove/docs/pull/63), closes [#52](https://github.com/genogrove/docs/issues/52))
- Documented grove constructor `order >= 2` validation, `fill_factor` parameter, and deserialization error handling ([#64](https://github.com/genogrove/docs/pull/64), closes [#56](https://github.com/genogrove/docs/issues/56), closes [#57](https://github.com/genogrove/docs/issues/57), closes [#59](https://github.com/genogrove/docs/issues/59))
- Renamed `overlap()` → `overlaps()` in all code examples and prose; bumped version to 0.17.0; documented zlib compression in serialization; fixed stale compiler versions in `user_guide.md`; added Doxygen directives for `sorted_t`, `bulk_t`, `string_hash`, `key_type_base` ([#70](https://github.com/genogrove/docs/pull/70), closes [#65](https://github.com/genogrove/docs/issues/65), closes [#66](https://github.com/genogrove/docs/issues/66), closes [#67](https://github.com/genogrove/docs/issues/67), closes [#68](https://github.com/genogrove/docs/issues/68), closes [#69](https://github.com/genogrove/docs/issues/69))

## 2026-03-02

### Added
- Documented `bam_reader` header access methods (`get_header()`, `get_reference_names()`) in I/O guide ([#45](https://github.com/genogrove/docs/pull/45), closes [#36](https://github.com/genogrove/docs/issues/36))
- Added missing Doxygen directives for BED support types (`rgb_color`, `thick_info`, `block_info`), BAM/SAM types (`sam_flags`, `sam_tag`), and serialization utilities (`serialization_traits`, `serializer`) ([#46](https://github.com/genogrove/docs/pull/46), closes [#37](https://github.com/genogrove/docs/issues/37))
- Added `bed_reader_options` and `gff_reader_options` Doxygen directives; consolidated all reader options into a dedicated API reference section ([#50](https://github.com/genogrove/docs/pull/50))

### Fixed
- Fixed code examples discarding `[[nodiscard]]` return values from `data_registry::deserialize()`, `size()`, `empty()`, and `contains()` ([#47](https://github.com/genogrove/docs/pull/47), closes [#40](https://github.com/genogrove/docs/issues/40))

### Changed
- Updated `intersect()` examples to pass temporaries directly, reflecting the `const key_type&` parameter change ([#48](https://github.com/genogrove/docs/pull/48), closes [#41](https://github.com/genogrove/docs/issues/41))
- Documented `constexpr` support for data type constructors, operators, and overlap detection with compile-time example ([#49](https://github.com/genogrove/docs/pull/49), closes [#42](https://github.com/genogrove/docs/issues/42))
- Rewrote Error Handling section: readers now throw `std::runtime_error` by default; documented lenient mode via options structs; added try-catch to main reader examples ([#50](https://github.com/genogrove/docs/pull/50), closes [#43](https://github.com/genogrove/docs/issues/43))
- Bumped version to 0.16.0 in `conf.py` and README badge ([#51](https://github.com/genogrove/docs/pull/51), closes [#44](https://github.com/genogrove/docs/issues/44))

## 2026-02-27

### Added
- Added dedicated grove loading guide (`loading_data.md`) with BED (incremental + bulk), GFF/GTF, and BAM/SAM examples ([#34](https://github.com/genogrove/docs/pull/34), closes [#23](https://github.com/genogrove/docs/issues/23), closes [#24](https://github.com/genogrove/docs/issues/24), closes [#25](https://github.com/genogrove/docs/issues/25))
- Documented error handling pattern for file readers with `get_error_message()` post-loop check ([#35](https://github.com/genogrove/docs/pull/35), closes [#18](https://github.com/genogrove/docs/issues/18))

### Issues filed
- [genogrove/genogrove#110](https://github.com/genogrove/genogrove/issues/110) — Throw on parse errors instead of silently stopping iteration

### Changed
- Moved grove loading examples from I/O guide to grove section ([#34](https://github.com/genogrove/docs/pull/34))

## 2026-02-26

### Added
- Added serialization guide covering grove persistence, combined `data_registry` serialization, and custom type serialization ([#30](https://github.com/genogrove/docs/pull/30), partially addresses [#15](https://github.com/genogrove/docs/issues/15))
- Documented mixed BED format support (BED3/BED6/BED12) in I/O guide ([#31](https://github.com/genogrove/docs/pull/31), closes [#16](https://github.com/genogrove/docs/issues/16))
- Documented non-copyable/movable ownership pattern for file readers in I/O guide ([#32](https://github.com/genogrove/docs/pull/32), closes [#17](https://github.com/genogrove/docs/issues/17))
- Added missing Doxygen reference directives for I/O entry types (`bed_entry`, `gff_entry`, `sam_entry`), BAM/SAM types (`alignment_flags`, `bam_reader_options`, `cigar_element`, `mate_info`), enums (`filetype`, `compression_type`, `gff_format`, `cigar_op`), and data types (`numeric`, `kmer`, `data_registry`, `index`, `index_registry`) ([#27](https://github.com/genogrove/docs/pull/27), closes [#12](https://github.com/genogrove/docs/issues/12))

### Fixed
- Fixed wrong API signatures for `get_edges()`, `get_edge_list()`, and `remove_edge()` in `graph_manipulation.md` ([#33](https://github.com/genogrove/docs/pull/33), closes [#20](https://github.com/genogrove/docs/issues/20))
- Fixed orphaned guide pages not reachable from sidebar navigation ([#28](https://github.com/genogrove/docs/pull/28), closes [#13](https://github.com/genogrove/docs/issues/13))
- Removed stale `sphinx-immaterial` dependency from `requirements.txt` ([#29](https://github.com/genogrove/docs/pull/29), closes [#14](https://github.com/genogrove/docs/issues/14))

### Changed
- Extended GFF/GTF section in I/O guide with precise field types, format detection explanation, coordinate conversion note, attribute access patterns with fallback behavior, GTF validation rules, and convenience methods ([#26](https://github.com/genogrove/docs/pull/26))
- Removed internal base classes (`file_reader_base`, `file_reader`) from I/O API reference ([#27](https://github.com/genogrove/docs/pull/27))
- Organized I/O API reference into Readers, Entry Types, BAM/SAM Types, and Enums sections ([#27](https://github.com/genogrove/docs/pull/27))
- Expanded sidebar navigation by default (`show_nav_level: 2`) and added cross-references to Linking Keys and Graph Manipulation on the grove page ([#28](https://github.com/genogrove/docs/pull/28))

### Issues filed
- [#24](https://github.com/genogrove/docs/issues/24) — Add GFF/GTF grove loading example to grove user guide
- [#25](https://github.com/genogrove/docs/issues/25) — Add BAM/SAM grove loading example to grove user guide

## 2026-02-25

### Added
- Added BAM/SAM/CRAM reader section to I/O guide with iterator usage, filtering options, `sam_entry` fields, CIGAR operations, tag access, convenience methods, and grove loading example ([#22](https://github.com/genogrove/docs/pull/22), closes [#11](https://github.com/genogrove/docs/issues/11))
- Added `CLAUDE.md` with project instructions ([#22](https://github.com/genogrove/docs/pull/22))

### Fixed
- Fixed broken code examples across guide pages: private member access, wrong `std::optional` patterns, incorrect BED field descriptions, wrong `insert_data_bulk` API, wrong `size()`/`vertex_count()` calls ([#21](https://github.com/genogrove/docs/pull/21), closes [#10](https://github.com/genogrove/docs/issues/10))
- Fixed version mismatch: updated `conf.py` and `README.md` badge to v0.15.2 ([#22](https://github.com/genogrove/docs/pull/22))

### Changed
- Updated `repos/genogrove` to v0.15.2 (was v0.13.1)

### Issues filed
- [#20](https://github.com/genogrove/docs/issues/20) — Wrong API signatures in `graph_manipulation.md` (`get_edge_list`, `get_edges`, `remove_edge`)
- [#10 comment](https://github.com/genogrove/docs/issues/10#issuecomment-3963767836) — Additional broken examples in `graph_manipulation.md`, `graph.md`, `io.md`, `examples.md`