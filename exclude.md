# exclude

#### Synopsis

Exclude elements matching a predicate from a stream.

#### Parameters

| Name       | Type      | Mandatory | Default  |
|:-----------|:--------- |:--------- |:---------|
| predicate  | Predicate | Yes       |   N/A    |

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

UStream.unixify(stream)
   .exclude(contains("a"))
   .to(stdOut()); // prints "b"

// Or

UStream.from(stream)
   .pipe(exclude(contains("a")))
   .to(stdOut()); // prints "b"
```