# exclude

#### Synopsis

Exclude elements matching a predicate from a stream.

This is the opposite behavior of [filter](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#filter-java.util.function.Predicate-).

#### Parameters

| Name       | Type      | Mandatory | Default  |
|:-----------|:--------- |:--------- |:---------|
| predicate  | Predicate | Yes       |   N/A    |

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

UnixStream.unixify(stream)
   .exclude(contains("a"))
   .to(stdOut()); // prints "b"

// Or

UnixStream.from(stream)
   .pipe(exclude(contains("a")))
   .to(stdOut()); // prints "b"

// Or

stream
    .filter(Predicates.exclude(contains("a")))
    .forEach(System.out::println); // prints "b"
```
