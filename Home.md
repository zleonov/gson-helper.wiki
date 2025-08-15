Overview
========

The gson-helper library is a Java utility library that extends Google Gson's capabilities by providing helper utilities, adapters, and factories for common serialization and deserialization scenarios. It solves the problem of working with complex Java types that Gson doesn't natively support, including Java 8+ `Optional` types, Google Guava collections, and Java 8+ time classes.

The primary goal is to simplify common JSON operations while providing a pre-configured Gson instance that works seamlessly with modern Java features and popular collection libraries.

Project specifications
======================

- **Java Version**: 8+
- **Gson Version**: 2.8.5+
- **Guava Version**: 26.0-jre+
- **Maven Coordinates**: `software.leonov.gson:gson-helper`

Key features
------------

- **Pre-configured Gson instance** with all custom adapters registered
- **Java 8+ Optional support** - serializes `Optional.empty()` as JSON null, `Optional.of(value)` as the value itself
- **Guava collection adapters** for `Multimap`, `Multiset`, and `Table` types
- **Java 8+ time support** via integration with gson-javatime-serialisers
- **Null-safe reading utilities** for primitive types with default values
- **JSON manipulation utilities** including prettification and element copying
- **Complex map key serialization** support
- **Round-trip integrity** ensuring serialization/deserialization consistency

Supported collection types
-------------------------

| Collection Type | Supported Implementations | Default for Deserialization |
|----------------|---------------------------|----------------------------|
| **Multimap** | ArrayListMultimap, HashMultimap, LinkedHashMultimap, TreeMultimap, LinkedListMultimap | ArrayListMultimap |
| **Multiset** | LinkedHashMultiset, HashMultiset, TreeMultiset, ConcurrentHashMultiset | LinkedHashMultiset |
| **Table** | HashBasedTable, TreeBasedTable | HashBasedTable |

Additional functionality
------------------------

- **JSON parsing utilities** for strings, readers, and input streams with charset support
- **Streaming operations** for copying between JsonReader and JsonWriter
- **Array utilities** for getting first and last elements from JsonArray
- **Pretty printing** for both JsonElement and JSON strings
- **Null-safe type reading** with configurable default values
