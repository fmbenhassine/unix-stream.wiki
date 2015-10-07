# Compact

#### Synopsis

Compacts a String by removing white spaces.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a  b", "c\td");
Compact compact = new Compact();

compact.apply(stream).forEach(System.out::println);// prints "ab", "cd"
```

