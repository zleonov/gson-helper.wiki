This page provides comprehensive examples of gson-helper's API functionality with practical code samples.

# Core API Methods

## GsonHelper.getGson()

Get the pre-configured Gson instance with all custom adapters registered:

```java
import software.leonov.util.gson.GsonHelper;
import com.google.gson.Gson;

Gson gson = GsonHelper.getGson();
// This instance includes:
// - Optional type adapters
// - Guava collection adapters (Multimap, Multiset, Table)
// - Java 8+ time support
// - Pretty printing enabled
// - Null serialization enabled
// - Complex map key serialization enabled
```

## GsonHelper.registerAll()

Register all gson-helper adapters with a custom GsonBuilder:

```java
import com.google.gson.GsonBuilder;

Gson customGson = GsonHelper.registerAll(
    Converters.registerAll(new GsonBuilder())
        .setDateFormat("yyyy-MM-dd HH:mm:ss")
        .excludeFieldsWithoutExposeAnnotation())
        .create();
```

# Null-Safe Reading Methods

## Reading Primitive Types with Defaults

```java
import com.google.gson.stream.JsonReader;
import java.io.StringReader;

// Example JSON with null values
String jsonWithNulls = """
{
    "boolValue": null,
    "intValue": null,
    "doubleValue": null,
    "longValue": null,
    "stringValue": null
}
""";

JsonReader reader = new JsonReader(new StringReader(jsonWithNulls));
reader.beginObject();

while (reader.hasNext()) {
    String name = reader.nextName();
    switch (name) {
        case "boolValue":
            Boolean boolVal = GsonHelper.nextBoolean(reader, true);
            System.out.println("Boolean: " + boolVal); // Boolean: true
            break;
        case "intValue":
            Integer intVal = GsonHelper.nextInteger(reader, 42);
            System.out.println("Integer: " + intVal); // Integer: 42
            break;
        case "doubleValue":
            Double doubleVal = GsonHelper.nextDouble(reader, 3.14);
            System.out.println("Double: " + doubleVal); // Double: 3.14
            break;
        case "longValue":
            Long longVal = GsonHelper.nextLong(reader, 1000L);
            System.out.println("Long: " + longVal); // Long: 1000
            break;
        case "stringValue":
            String stringVal = GsonHelper.nextString(reader, "default");
            System.out.println("String: " + stringVal); // String: default
            break;
    }
}
reader.endObject();
```

# JSON Parsing Utilities

## Parsing from Different Sources

```java
import java.io.*;
import java.nio.charset.StandardCharsets;

// Parse from String
JsonElement fromString = GsonHelper.parseJson("{\"key\": \"value\"}");

// Parse from Reader
JsonElement fromReader = GsonHelper.parseJson(
    new FileReader("data.json")
);

// Parse from InputStream (default charset)
JsonElement fromStream = GsonHelper.parseJson(
    new FileInputStream("data.json")
);

// Parse from InputStream with specific charset
JsonElement fromStreamWithCharset = GsonHelper.parseJson(
    new FileInputStream("data.json"), 
    StandardCharsets.UTF_8
);
```

## JSON Array Utilities

```java
import com.google.gson.JsonArray;
import com.google.gson.JsonParser;

// Create a JsonArray
JsonArray array = JsonParser.parseString("[\"first\", \"middle\", \"last\"]").getAsJsonArray();

// Get first and last elements
JsonElement first = GsonHelper.getFirst(array);
JsonElement last = GsonHelper.getLast(array);

System.out.println("First: " + first.getAsString()); // First: first
System.out.println("Last: " + last.getAsString());   // Last: last

// Handle empty arrays
JsonArray emptyArray = new JsonArray();
JsonElement firstEmpty = GsonHelper.getFirst(emptyArray); // Returns null
JsonElement lastEmpty = GsonHelper.getLast(emptyArray);   // Returns null
```

# JSON Prettification

## Pretty Print JsonElement

```java
import com.google.gson.JsonObject;

JsonObject obj = new JsonObject();
obj.addProperty("name", "John Doe");
obj.addProperty("age", 30);
obj.addProperty("city", "New York");

String pretty = GsonHelper.prettify(obj);
System.out.println(pretty);
/*
Output:
{
  "name": "John Doe",
  "age": 30,
  "city": "New York"
}
*/
```

## Pretty Print JSON String

```java
String compactJson = "{\"users\":[{\"id\":1,\"name\":\"Alice\"},{\"id\":2,\"name\":\"Bob\"}]}";
String prettyJson = GsonHelper.prettify(compactJson);
System.out.println(prettyJson);
/*
Output:
{
  "users": [
    {
      "id": 1,
      "name": "Alice"
    },
    {
      "id": 2,
      "name": "Bob"
    }
  ]
}
*/
```

# Streaming Operations

## Copying Between JsonReader and JsonWriter

```java
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.StringReader;
import java.io.StringWriter;

// Source JSON
String sourceJson = "{\"key1\": \"value1\", \"key2\": [1, 2, 3]}";
JsonReader reader = new JsonReader(new StringReader(sourceJson));

// Destination
StringWriter stringWriter = new StringWriter();
JsonWriter writer = new JsonWriter(stringWriter);
writer.setIndent("  "); // Pretty printing

// Copy from reader to writer
GsonHelper.copy(reader, writer);
writer.close();

String result = stringWriter.toString();
System.out.println(result);
/*
Output:
{
  "key1": "value1",
  "key2": [
    1,
    2,
    3
  ]
}
*/
```

## Writing JsonElement to JsonWriter

```java
import com.google.gson.JsonObject;
import com.google.gson.JsonArray;

// Create a JsonElement
JsonObject root = new JsonObject();
root.addProperty("message", "Hello World");

JsonArray numbers = new JsonArray();
numbers.add(1);
numbers.add(2);
numbers.add(3);
root.add("numbers", numbers);

// Write to JsonWriter
StringWriter stringWriter = new StringWriter();
JsonWriter writer = new JsonWriter(stringWriter);
writer.setIndent("  ");

GsonHelper.writeElement(root, writer);
writer.close();

String output = stringWriter.toString();
System.out.println(output);
/*
Output:
{
  "message": "Hello World",
  "numbers": [
    1,
    2,
    3
  ]
}
*/
```

# Optional Type Examples

## Basic Optional Serialization

```java
import java.util.Optional;
import java.util.Map;
import java.util.HashMap;

// Create objects with Optional fields
class Person {
    private String name;
    private Optional<String> email;
    private Optional<Integer> age;
    
    public Person(String name, Optional<String> email, Optional<Integer> age) {
        this.name = name;
        this.email = email;
        this.age = age;
    }
    
    // getters...
}

Person person1 = new Person("Alice", Optional.of("alice@example.com"), Optional.of(25));
Person person2 = new Person("Bob", Optional.empty(), Optional.empty());

Gson gson = GsonHelper.getGson();

String json1 = gson.toJson(person1);
// Result: {"name":"Alice","email":"alice@example.com","age":25}

String json2 = gson.toJson(person2);
// Result: {"name":"Bob","email":null,"age":null}
```

## Optional in Collections

```java
import java.util.Arrays;
import java.util.List;
import com.google.gson.reflect.TypeToken;

List<Optional<String>> optionalList = Arrays.asList(
    Optional.of("present"),
    Optional.empty(),
    Optional.of("also present")
);

String json = gson.toJson(optionalList);
// Result: ["present",null,"also present"]

TypeToken<List<Optional<String>>> type = new TypeToken<List<Optional<String>>>() {};
List<Optional<String>> restored = gson.fromJson(json, type.getType());

System.out.println(restored.get(0).orElse("missing")); // "present"
System.out.println(restored.get(1).orElse("missing")); // "missing"
System.out.println(restored.get(2).orElse("missing")); // "also present"
```

# Guava Collection Examples

## Complex Multimap Example

```java
import com.google.guava.collect.LinkedHashMultimap;
import com.google.guava.collect.Multimap;

// Create a complex Multimap structure
Multimap<String, Map<String, Object>> complexMultimap = LinkedHashMultimap.create();

Map<String, Object> userData1 = Map.of("id", 1, "active", true);
Map<String, Object> userData2 = Map.of("id", 2, "active", false);
Map<String, Object> userData3 = Map.of("id", 3, "active", true);

complexMultimap.put("admins", userData1);
complexMultimap.put("users", userData2);
complexMultimap.put("users", userData3);

String json = gson.toJson(complexMultimap);
/*
Result:
{
  "admins": [{"id": 1, "active": true}],
  "users": [{"id": 2, "active": false}, {"id": 3, "active": true}]
}
*/

TypeToken<Multimap<String, Map<String, Object>>> type = 
    new TypeToken<Multimap<String, Map<String, Object>>>() {};
Multimap<String, Map<String, Object>> restored = gson.fromJson(json, type.getType());
```

## Nested Table Example

```java
import com.google.guava.collect.HashBasedTable;
import com.google.guava.collect.Table;

// Create a Table representing a spreadsheet-like structure
Table<String, String, Double> salesData = HashBasedTable.create();

// Quarter -> Product -> Sales Amount
salesData.put("Q1", "ProductA", 1000.50);
salesData.put("Q1", "ProductB", 1500.75);
salesData.put("Q2", "ProductA", 1200.25);
salesData.put("Q2", "ProductB", 1800.00);
salesData.put("Q3", "ProductA", 1100.00);

String json = gson.toJson(salesData);
/*
Result:
{
  "Q1": {"ProductA": 1000.5, "ProductB": 1500.75},
  "Q2": {"ProductA": 1200.25, "ProductB": 1800.0},
  "Q3": {"ProductA": 1100.0}
}
*/

TypeToken<Table<String, String, Double>> type = 
    new TypeToken<Table<String, String, Double>>() {};
Table<String, String, Double> restored = gson.fromJson(json, type.getType());

// Access data
Double q1ProductA = restored.get("Q1", "ProductA"); // 1000.5
```

## Multiset with Custom Objects

```java
import com.google.guava.collect.HashMultiset;
import com.google.guava.collect.Multiset;

class Product {
    private String name;
    private String category;
    
    public Product(String name, String category) {
        this.name = name;
        this.category = category;
    }
    
    // equals, hashCode, getters...
}

Multiset<Product> inventory = HashMultiset.create();
inventory.add(new Product("Laptop", "Electronics"), 5);
inventory.add(new Product("Mouse", "Electronics"), 10);
inventory.add(new Product("Desk", "Furniture"), 3);

String json = gson.toJson(inventory);
/*
Result: A JSON object where keys are serialized Product objects 
and values are their counts
*/

TypeToken<Multiset<Product>> type = new TypeToken<Multiset<Product>>() {};
Multiset<Product> restored = gson.fromJson(json, type.getType());
```

# Error Handling Examples

## Graceful Null Handling

```java
// Example of robust JSON parsing with null handling
String problematicJson = """
{
    "requiredField": "value",
    "optionalNumber": null,
    "optionalBoolean": null,
    "optionalString": null
}
""";

JsonReader reader = new JsonReader(new StringReader(problematicJson));
reader.beginObject();

String requiredField = null;
Integer optionalNumber = 0;
Boolean optionalBoolean = false;
String optionalString = "default";

while (reader.hasNext()) {
    String name = reader.nextName();
    switch (name) {
        case "requiredField":
            requiredField = reader.nextString();
            break;
        case "optionalNumber":
            optionalNumber = GsonHelper.nextInteger(reader, 0);
            break;
        case "optionalBoolean":
            optionalBoolean = GsonHelper.nextBoolean(reader, false);
            break;
        case "optionalString":
            optionalString = GsonHelper.nextString(reader, "default");
            break;
        default:
            reader.skipValue(); // Skip unknown fields
            break;
    }
}
reader.endObject();

// All optional fields now have safe default values instead of null
```

## Type Safety with TypeToken

```java
import com.google.gson.reflect.TypeToken;

// CORRECT: Use TypeToken for complex generic types
TypeToken<Map<String, List<Optional<Integer>>>> complexType = 
    new TypeToken<Map<String, List<Optional<Integer>>>>() {};

Map<String, List<Optional<Integer>>> data = gson.fromJson(json, complexType.getType());

// INCORRECT: This will lose generic type information
// Map data = gson.fromJson(json, Map.class); // Don't do this!
```