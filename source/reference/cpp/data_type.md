# Data Types

The `genogrove::data_type` namespace contains genomic data type definitions and utilities.

## key_type_base Concept

The `key_type_base` concept defines the requirements for custom key types used with the grove:

- `a < b`, `a > b`, `a == b` — Comparison operators
- `T::overlaps(a, b)` — Static overlap detection returning `bool`
- `T::aggregate(a, b)` — Static pairwise aggregation returning `T`
- `a.to_string()` — String representation

All built-in key types (`interval`, `genomic_coordinate`, `numeric`, `kmer`) satisfy this concept.

A key type that has a start and an end needs three more members, which the concept does not check:
`static constexpr bool is_interval = true;`, `get_start()` and `get_end()`. The grove uses the
marker to select the search for range keys. Without it, `intersect()` and `flanking()` use the
search for point keys and return wrong results for a range key. See
{doc}`/guide/grove/custom_key_types`.

```{eval-rst}
.. doxygenconcept:: genogrove::data_type::key_type_base
```

`std::hash` is **not** part of `key_type_base`. It is required only by the `registry_value` concept
(see [registry](#registry)) and by `std::unordered_set` / `std::unordered_map`. `genomic_coordinate`,
`numeric` and `kmer` ship `std::hash` specializations in their own headers, each mixing exactly the
fields `operator==` compares, so they can be used as unordered-container keys and as `registry` keys
without a user-side hash. `interval` has no `std::hash` specialization.

## interval

```{eval-rst}
.. doxygenclass:: genogrove::data_type::interval
   :members:
   :undoc-members:
```

## genomic_coordinate

```{eval-rst}
.. doxygenclass:: genogrove::data_type::genomic_coordinate
   :members:
   :undoc-members:
```

## key

```{eval-rst}
.. doxygenclass:: genogrove::data_type::key
   :members:
   :undoc-members:
```

## query_result

```{eval-rst}
.. doxygenclass:: genogrove::data_type::query_result
   :members:
   :undoc-members:
```

## flanking_query_result

```{eval-rst}
.. doxygenclass:: genogrove::data_type::flanking_query_result
   :members:
   :undoc-members:
```

## numeric

```{eval-rst}
.. doxygenclass:: genogrove::data_type::numeric
   :members:
   :undoc-members:
```

## kmer

```{eval-rst}
.. doxygenclass:: genogrove::data_type::kmer
   :members:
   :undoc-members:
```

## registry

```{eval-rst}
.. doxygenclass:: genogrove::data_type::registry
   :members:
   :undoc-members:
```

### registry_value

`registry_value` is the rule for the key type of a `registry`: the type can be compared with `==` and has a `std::hash`.

```{eval-rst}
.. doxygenconcept:: genogrove::data_type::registry_value
```

## Serialization Utilities

### has_serialize and has_deserialize

These two concepts decide how `serializer<T>` writes and reads a type. A type with a `serialize(std::ostream&) const` member and a static `deserialize(std::istream&)` uses those functions. Each other type uses `serialization_traits<T>`. `serializer<T>` selects its write function and its read function separately, so give a type the two functions or none: a type with only `serialize` writes with its own function and reads with `serialization_traits<T>`.

```{eval-rst}
.. doxygenconcept:: genogrove::data_type::has_serialize
```

```{eval-rst}
.. doxygenconcept:: genogrove::data_type::has_deserialize
```

### serialization_traits

```{eval-rst}
.. doxygenstruct:: genogrove::data_type::serialization_traits
   :members:
   :undoc-members:
```

### serialization_traits for std::string

`serialization_traits` has a separate version for `std::string` (a specialization). It writes the
length of the string as a 4-byte number (little-endian: the lowest byte first) and then the bytes
of the string. This is the format of each `std::string` payload and of each key of a
`registry<std::string>`.

- The length field has 32 bits. `serialize` does not check the length. A string of 4 GiB
  (4 × 1024³ bytes) or more is **cut**: only its length modulo 2^32 bytes are written, with no
  error, and `deserialize` returns the cut string. The remaining data is lost.
- `deserialize` throws `std::runtime_error` on a stream error. The constant
  `serialization_traits<std::string>::min_probe_length` is 64 KiB (65536). For a stored length of
  that size or more on a {term}`seekable` stream, `deserialize` first checks that the stream
  holds that many bytes, and throws `std::runtime_error` if it does not.

```{eval-rst}
.. doxygenstruct:: genogrove::data_type::serialization_traits< std::string >
   :members:
   :undoc-members:
```

### serializer

```{eval-rst}
.. doxygenstruct:: genogrove::data_type::serializer
   :members:
   :undoc-members:
```
