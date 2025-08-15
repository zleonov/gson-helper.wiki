Getting started with gson-helper is straightforward. The library provides a pre-configured Gson instance that works out of the box with Java 8+ features and Guava collections.

# Installation

Add the gson-helper dependency to your Maven project:

```xml
<dependency>
    <groupId>software.leonov.gson</groupId>
    <artifactId>gson-helper</artifactId>
    <version>1.0.0</version>
</dependency>
```

# Basic usage

The simplest way to use gson-helper is through the pre-configured Gson instance:

```java
import software.leonov.util.gson.GsonHelper;
import com.google.gson.Gson;

// Get the pre-configured Gson instance
Gson gson = GsonHelper.getGson();

// Serialize objects to JSON
String json = gson.toJson(myObject);

// Deserialize JSON to objects
MyClass obj = gson.fromJson(json, MyClass.class);
```

## Working with Optional

gson-helper provides seamless support for Java 8+ Optional types:

```java
import java.util.Optional;
import java.util.Map;
import com.google.guava.collect.ImmutableMap;

// Create a map with Optional values
Map<String, Optional<Integer>> data = ImmutableMap.of(
    "one", Optional.of(1),
    "two", Optional.empty(),
    "three", Optional.of(3)
);

// Serialize to JSON
String json = gson.toJson(data);
// Result: {"one": 1, "two": null, "three": 3}

// Deserialize back to Optional values
TypeToken<Map<String, Optional<Integer>>> type = 
    new TypeToken<Map<String, Optional<Integer>>>() {};
Map<String, Optional<Integer>> restored = gson.fromJson(json, type.getType());
```

## Working with Guava Collections

gson-helper supports all major Guava collection types:

### Multimap Example

```java
import com.google.guava.collect.ImmutableMultimap;
import com.google.guava.collect.Multimap;

// Create a Multimap
Multimap<String, Integer> multimap = ImmutableMultimap.of(
    "numbers", 1, "numbers", 2, "numbers", 3,
    "letters", 4, "special", 5
);

// Serialize to JSON
String json = gson.toJson(multimap);
// Result: {"numbers": [1, 2, 3], "letters": [4], "special": [5]}

// Deserialize back to Multimap
TypeToken<Multimap<String, Integer>> type = 
    new TypeToken<Multimap<String, Integer>>() {};
Multimap<String, Integer> restored = gson.fromJson(json, type.getType());
```

### Multiset Example

```java
import com.google.guava.collect.HashMultiset;
import com.google.guava.collect.Multiset;

// Create a Multiset with element counts
Multiset<String> multiset = HashMultiset.create();
multiset.add("apple", 3);
multiset.add("banana", 2);
multiset.add("cherry", 1);

// Serialize to JSON
String json = gson.toJson(multiset);
// Result: {"apple": 3, "banana": 2, "cherry": 1}

// Deserialize back to Multiset
TypeToken<Multiset<String>> type = new TypeToken<Multiset<String>>() {};
Multiset<String> restored = gson.fromJson(json, type.getType());
```

### Table Example

```java
import com.google.guava.collect.HashBasedTable;
import com.google.guava.collect.Table;

// Create a Table (two-dimensional map)
Table<String, String, Integer> table = HashBasedTable.create();
table.put("row1", "col1", 1);
table.put("row1", "col2", 2);
table.put("row2", "col1", 3);

// Serialize to JSON
String json = gson.toJson(table);
// Result: {"row1": {"col1": 1, "col2": 2}, "row2": {"col1": 3}}

// Deserialize back to Table
TypeToken<Table<String, String, Integer>> type = 
    new TypeToken<Table<String, String, Integer>>() {};
Table<String, String, Integer> restored = gson.fromJson(json, type.getType());
```

# Advanced usage

## Custom Gson Configuration

If you need a custom Gson configuration with gson-helper's adapters:

```java
import com.google.gson.GsonBuilder;

// Create a custom Gson instance with gson-helper adapters
Gson customGson = GsonHelper.registerAll(
    Converters.registerAll(new GsonBuilder())
        .setPrettyPrinting()
        .serializeNulls()
        .disableHtmlEscaping())
        .enableComplexMapKeySerialization()
        .create();
```

## Null-Safe Reading

gson-helper provides null-safe reading methods for primitive types:

```java
import com.google.gson.stream.JsonReader;

JsonReader reader = new JsonReader(new StringReader("{\"value\": null}"));
reader.beginObject();
reader.nextName(); // "value"

// Read with default value if null
Boolean boolValue = GsonHelper.nextBoolean(reader, true);     // Returns true
Integer intValue = GsonHelper.nextInteger(reader, 42);       // Returns 42
String stringValue = GsonHelper.nextString(reader, "default"); // Returns "default"
```

## JSON Utilities

gson-helper includes convenient JSON manipulation utilities:

```java
// Parse JSON from various sources
JsonElement element1 = GsonHelper.parseJson("{\"key\": \"value\"}");
JsonElement element2 = GsonHelper.parseJson(new FileReader("data.json"));
JsonElement element3 = GsonHelper.parseJson(inputStream, StandardCharsets.UTF_8);

// Pretty print JSON
String compactJson = "{\"key\":\"value\"}";
String prettyJson = GsonHelper.prettify(compactJson);
// Result:
// {
//   "key": "value"
// }

// Work with JsonArray
JsonArray array = JsonParser.parseString("[1, 2, 3]").getAsJsonArray();
JsonElement first = GsonHelper.getFirst(array);  // 1
JsonElement last = GsonHelper.getLast(array);    // 3
```

# Best practices

1. **Use the pre-configured instance**: `GsonHelper.getGson()` is configured with all necessary adapters and settings
2. **Type safety**: Always use `TypeToken` for complex generic types to maintain compile-time type safety
3. **Round-trip testing**: Test serialization and deserialization to ensure data integrity
4. **Null handling**: Use gson-helper's null-safe reading methods when parsing untrusted JSON
5. **Performance**: The pre-configured Gson instance is thread-safe and can be reused across your application

# Error handling

Common issues and solutions:

- **Missing type information**: Use `TypeToken` for generic types instead of raw classes
- **Null pointer exceptions**: Use gson-helper's null-safe reading methods
- **Unsupported collection types**: Ensure you're using supported Guava collection implementations
- **Circular references**: Consider using `@JsonAdapter` or custom serializers for complex object graphs