This page answers frequently asked questions about gson-helper usage and common issues.

# General Questions

## Q: What is gson-helper and why should I use it?

**A:** gson-helper is a utility library that extends Google Gson with support for modern Java features like `Optional`, Guava collections (`Multimap`, `Multiset`, `Table`), and Java 8+ time types. It provides a pre-configured Gson instance that works seamlessly with these types, eliminating the need to manually configure adapters.

## Q: What Java version is required?

**A:** gson-helper requires Java 8 or later due to its support for `Optional` and time API features.

## Q: Is gson-helper thread-safe?

**A:** Yes, the pre-configured Gson instance returned by `GsonHelper.getGson()` is thread-safe and can be safely used across multiple threads. You can reuse this instance throughout your application.

## Q: Can I use gson-helper with my existing Gson configuration?

**A:** Yes! Use `GsonHelper.registerAll()` to add gson-helper's adapters to your existing `GsonBuilder`:

```java
Gson customGson = GsonHelper.registerAll(
    new GsonBuilder()
        .setDateFormat("yyyy-MM-dd")
        .excludeFieldsWithoutExposeAnnotation())
        .create();
```

# Optional Support

## Q: How does gson-helper handle Optional values?

**A:** gson-helper serializes `Optional.empty()` as JSON `null` and `Optional.of(value)` as the wrapped value directly:

```java
Optional<String> empty = Optional.empty();      // Serializes to: null
Optional<String> present = Optional.of("test"); // Serializes to: "test"
```

## Q: Can I serialize Optional fields in objects?

**A:** Yes, Optional fields are fully supported:

```java
class User {
    String name;                    // Required field
    Optional<String> email;         // Optional field
    Optional<Integer> age;          // Optional field
}

// JSON: {"name": "John", "email": "john@example.com", "age": null}
```

## Q: Why don't I see "Optional" in the JSON output?

**A:** This is by design. gson-helper unwraps Optional values to keep JSON clean and interoperable. The Optional wrapper is only relevant in Java code, not in the JSON representation.

# Guava Collections

## Q: Which Guava collection types are supported?

**A:** gson-helper supports:
- **Multimap**: ArrayListMultimap, HashMultimap, LinkedHashMultimap, TreeMultimap, LinkedListMultimap
- **Multiset**: LinkedHashMultiset, HashMultiset, TreeMultiset, ConcurrentHashMultiset  
- **Table**: HashBasedTable, TreeBasedTable

## Q: What happens when I deserialize to a Multimap without specifying the implementation?

**A:** gson-helper uses sensible defaults:
- `ArrayListMultimap` for Multimap
- `LinkedHashMultiset` for Multiset
- `HashBasedTable` for Table

## Q: How are Guava collections represented in JSON?

**A:**
- **Multimap**: `{"key": [value1, value2]}`
- **Multiset**: `{"element": count}`
- **Table**: `{"rowKey": {"columnKey": value}}`

## Q: Can I use complex objects as Multimap values?

**A:** Yes, gson-helper supports complex nested structures:

```java
Multimap<String, User> usersByRole = ArrayListMultimap.create();
usersByRole.put("admin", new User("Alice"));
usersByRole.put("admin", new User("Bob"));
// JSON: {"admin": [{"name": "Alice"}, {"name": "Bob"}]}
```

# Type Safety and Generics

## Q: Why do I get ClassCastException when deserializing generic types?

**A:** You need to use `TypeToken` for complex generic types. This is a Gson requirement, not specific to gson-helper:

```java
// CORRECT
TypeToken<Map<String, Optional<Integer>>> type = 
    new TypeToken<Map<String, Optional<Integer>>>() {};
Map<String, Optional<Integer>> data = gson.fromJson(json, type.getType());

// INCORRECT - loses generic type information
Map data = gson.fromJson(json, Map.class);
```

## Q: When should I use TypeToken?

**A:** Use `TypeToken` whenever you're working with:
- Generic collections: `List<T>`, `Map<K,V>`
- Nested generics: `Map<String, List<Integer>>`
- Optional types: `Optional<T>`
- Guava collections: `Multimap<K,V>`, `Multiset<T>`, `Table<R,C,V>`

# Error Handling

## Q: How do I handle null values safely?

**A:** Use gson-helper's null-safe reading methods:

```java
// Instead of reader.nextInt() which throws on null
Integer value = GsonHelper.nextInteger(reader, 0); // Returns 0 if null

// Available for all primitive types
Boolean bool = GsonHelper.nextBoolean(reader, false);
Double dbl = GsonHelper.nextDouble(reader, 0.0);
Long lng = GsonHelper.nextLong(reader, 0L);
String str = GsonHelper.nextString(reader, "");
```

## Q: What happens if I try to deserialize incompatible JSON?

**A:** gson-helper follows Gson's standard error handling:
- Incompatible types throw `JsonSyntaxException`
- Missing fields get default values (null for objects, 0 for primitives)
- Extra fields are ignored unless using strict mode

## Q: How do I debug serialization issues?

**A:** 
1. Use pretty printing to inspect JSON structure: `GsonHelper.prettify(json)`
2. Enable Gson's lenient mode for debugging: `new JsonReader(reader).setLenient(true)`
3. Check that you're using `TypeToken` for generic types
4. Verify your objects have proper equals/hashCode methods

# Performance

## Q: Is there a performance overhead?

**A:** gson-helper's adapters are lightweight and add minimal overhead. The pre-configured Gson instance is optimized for common use cases. For high-performance scenarios, you can create a custom Gson instance with only the adapters you need.

## Q: Should I cache the Gson instance?

**A:** Yes, `GsonHelper.getGson()` returns the same thread-safe instance, but you can cache it locally for better performance:

```java
private static final Gson GSON = GsonHelper.getGson();
```

# Integration

## Q: Can I use gson-helper with Spring Boot?

**A:** Yes, gson-helper works with any framework that uses Gson. For Spring Boot, you can configure it as your JSON processor:

```java
@Configuration
public class GsonConfig {
    @Bean
    public Gson gson() {
        return GsonHelper.getGson();
    }
}
```

## Q: Does gson-helper work with retrofit/OkHttp?

**A:** Yes, you can use gson-helper with any library that accepts a Gson instance:

```java
Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(GsonConverterFactory.create(GsonHelper.getGson()))
    .build();
```

## Q: Can I use gson-helper in Android projects?

**A:** Yes, gson-helper is compatible with Android. However, be aware that some Guava features may not be available on older Android versions.

# Troubleshooting

## Q: My Optional fields are not being serialized correctly

**A:** Ensure you're using the gson-helper Gson instance and not a plain Gson instance:

```java
// CORRECT
Gson gson = GsonHelper.getGson();

// INCORRECT
Gson gson = new Gson(); // Missing Optional adapters
```

## Q: Guava collections are not deserializing properly

**A:** Check that:
1. You're using `TypeToken` for the collection type
2. You're using a supported Guava collection implementation
3. The JSON structure matches the expected format

## Q: I'm getting "circular reference" errors

**A:** This is a Gson limitation, not specific to gson-helper. Consider:
1. Restructuring your object graph to avoid cycles
2. Using `@JsonIgnore` or `@Expose` annotations
3. Implementing custom serializers for complex cases

## Q: Performance is slower than expected

**A:** 
1. Ensure you're reusing the Gson instance instead of creating new ones
2. Consider using streaming API for large datasets
3. Profile your code to identify actual bottlenecks
4. For very simple cases, consider using plain Gson without additional adapters