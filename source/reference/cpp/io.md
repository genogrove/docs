# I/O

The `genogrove::io` namespace contains file readers and parsers for genomic file formats.

## Readers

### filetype_detector

```{eval-rst}
.. doxygenclass:: genogrove::io::filetype_detector
   :members:
   :undoc-members:
```

### bed_reader

```{eval-rst}
.. doxygenclass:: genogrove::io::bed_reader
   :members:
   :undoc-members:
```

### gff_reader

```{eval-rst}
.. doxygenclass:: genogrove::io::gff_reader
   :members:
   :undoc-members:
```

### bam_reader

```{eval-rst}
.. doxygenclass:: genogrove::io::bam_reader
   :members:
   :undoc-members:
```

### fasta_reader

```{eval-rst}
.. doxygenclass:: genogrove::io::fasta_reader
   :members:
   :undoc-members:
```

### fasta_index

```{eval-rst}
.. doxygenclass:: genogrove::io::fasta_index
   :members:
   :undoc-members:
```

### file_reader

`file_reader<EntryType>` is the shared shape of every reader. `EntryType` is the record type the reader returns, for example `bed_entry` for `bed_reader`. You normally use a format-specific reader such as `bed_reader`. See {doc}`/guide/io/index` for a complete example.

```{eval-rst}
.. doxygenclass:: genogrove::io::file_reader
   :members:
   :undoc-members:
```

### file_reader_base

`file_reader_base` holds the calls that do not depend on the record type: `has_next()`, `get_error_message()` and `get_current_line()`. Its entry says what `get_current_line()` counts for the BED, GFF and BAM readers.

```{eval-rst}
.. doxygenclass:: genogrove::io::file_reader_base
   :members:
   :undoc-members:
```

### file_reader_iterator

This type lets a `for` loop run over a reader. You rarely write its name. A loop that ends without an exception has usually reached the end of the file; on a compressed file that is cut off or damaged it can end early. A reader throws `std::runtime_error` for an error; use `e.what()` in the `catch` block to read the message. The comment shown below says to check `get_error_message()` after the loop. That comment is not correct (genogrove/genogrove#734); the text here is.

```{eval-rst}
.. doxygenclass:: genogrove::io::file_reader_iterator
   :members:
   :undoc-members:
```

### vcf_reader

```{eval-rst}
.. doxygenclass:: genogrove::io::vcf_reader
   :members:
   :undoc-members:
```

### tabix_reader

RAII wrapper over an htslib tabix region iterator. Backs the `region` option on
the BED/GFF readers; usable directly to stream the raw lines overlapping a locus.

```{eval-rst}
.. doxygenclass:: genogrove::io::tabix_reader
   :members:
   :undoc-members:
```


## Entry Types

### bed_entry

```{eval-rst}
.. doxygenclass:: genogrove::io::bed_entry
   :members:
   :undoc-members:
```

### gff_entry

```{eval-rst}
.. doxygenstruct:: genogrove::io::gff_entry
   :members:
   :undoc-members:
```

### gff_attributes

The type of `gff_entry::attributes` (genogrove 0.28.0): the names of column 9, each with one or
more values. See {doc}`the GFF guide </guide/io/gff>` for examples.

```{eval-rst}
.. doxygenclass:: genogrove::io::gff_attributes
   :members:
   :undoc-members:
```

### sam_entry

```{eval-rst}
.. doxygenstruct:: genogrove::io::sam_entry
   :members:
   :undoc-members:
```

### fasta_entry

```{eval-rst}
.. doxygenstruct:: genogrove::io::fasta_entry
   :members:
   :undoc-members:
```

### vcf_entry

```{eval-rst}
.. doxygenstruct:: genogrove::io::vcf_entry
   :members:
   :undoc-members:
```

### sample_genotype

```{eval-rst}
.. doxygenstruct:: genogrove::io::sample_genotype
   :members:
   :undoc-members:
```

## Reader Options

### bed_reader_options

```{eval-rst}
.. doxygenstruct:: genogrove::io::bed_reader_options
   :members:
   :undoc-members:
```

### gff_reader_options

```{eval-rst}
.. doxygenstruct:: genogrove::io::gff_reader_options
   :members:
   :undoc-members:
```

### bam_reader_options

```{eval-rst}
.. doxygenstruct:: genogrove::io::bam_reader_options
   :members:
   :undoc-members:
```

### fasta_reader_options

```{eval-rst}
.. doxygenstruct:: genogrove::io::fasta_reader_options
   :members:
   :undoc-members:
```

### vcf_reader_options

```{eval-rst}
.. doxygenstruct:: genogrove::io::vcf_reader_options
   :members:
   :undoc-members:
```

## BED Support Types

### rgb_color

```{eval-rst}
.. doxygenstruct:: genogrove::io::rgb_color
   :members:
   :undoc-members:
```

### thick_info

```{eval-rst}
.. doxygenstruct:: genogrove::io::thick_info
   :members:
   :undoc-members:
```

### block_info

```{eval-rst}
.. doxygenstruct:: genogrove::io::block_info
   :members:
   :undoc-members:
```

## BAM/SAM Types

### sam_flags

```{eval-rst}
.. doxygenstruct:: genogrove::io::sam_flags
   :members:
   :undoc-members:
```

### alignment_flags

```{eval-rst}
.. doxygenclass:: genogrove::io::alignment_flags
   :members:
   :undoc-members:
```

### cigar_element

```{eval-rst}
.. doxygenstruct:: genogrove::io::cigar_element
   :members:
   :undoc-members:
```

### cigar_string

The CIGAR of one alignment: its `cigar_element` values in order.

```{eval-rst}
.. doxygentypedef:: genogrove::io::cigar_string
```

### mate_info

In a record from `bam_reader`, `chrom` is never empty: it is `"="` when the mate is on the same reference as the read, the reference name when the mate is on another reference, and `"*"` when the mate has no reference. The comment shown below says "empty if `*`". That comment is not correct (genogrove/genogrove#734).

```{eval-rst}
.. doxygenstruct:: genogrove::io::mate_info
   :members:
   :undoc-members:
```

### sam_tag

```{eval-rst}
.. doxygenstruct:: genogrove::io::sam_tag
   :members:
   :undoc-members:
```

### sam_tag_value

The value of one optional tag. It holds one of several types, for example a number or a string.

```{eval-rst}
.. doxygentypedef:: genogrove::io::sam_tag_value
```

### sam_tags

All optional tags of one alignment, each under its two-letter tag name.

```{eval-rst}
.. doxygentypedef:: genogrove::io::sam_tags
```

## VCF Support Types

### vcf_info_value

```{eval-rst}
.. doxygentypedef:: genogrove::io::vcf_info_value
```

### vcf_format_value

```{eval-rst}
.. doxygentypedef:: genogrove::io::vcf_format_value
```

### vcf_info

The INFO column of one variant: each key with its `vcf_info_value`.

```{eval-rst}
.. doxygentypedef:: genogrove::io::vcf_info
```

## .gg Format Types

### gg_header

```{eval-rst}
.. doxygenstruct:: genogrove::io::gg_header
   :members:
   :undoc-members:
```

## Enums

### filetype

```{eval-rst}
.. doxygenenum:: genogrove::io::filetype
```

### compression_type

```{eval-rst}
.. doxygenenum:: genogrove::io::compression_type
```

### gff_format

```{eval-rst}
.. doxygenenum:: genogrove::io::gff_format
```

### cigar_op

```{eval-rst}
.. doxygenenum:: genogrove::io::cigar_op
```

### gg_payload_type

```{eval-rst}
.. doxygenenum:: genogrove::io::gg_payload_type
```
