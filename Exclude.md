# Exclude

#### Synopsis

Exclude elements matching a predicate from a stream.

#### Parameters

| Name       | Type      | Mandatory | Default  |
|:-----------|:--------- |:--------- |:---------|
| predicate  | Predicate | Yes       |   N/A    |

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

XStream.unixify(stream)
   .exclude(contains("a"))
   .to(stdOut()); // prints "b"

// Or

XStream.from(stream)
   .pipe(exclude(contains("a")))
   .to(stdOut()); // prints "b"
```
