# grep

#### Synopsis

Keeps elements containing a given pattern in a stream of Strings.

#### Parameters

| Name       | Type   | Mandatory | Default  |
|:-----------|:------ |:--------- |:---------|
| pattern    | String | Yes       |   N/A    |

#### Example

```java
Stream<String> stream = Stream.of("a", "ab", "bc");

UnixStream.unixify(stream)
   .grep("a")
   .to(stdOut()); // prints "a", "ab"

// Or

UnixStream.from(stream)
   .pipe(grep("a"))
   .to(stdOut()); // prints "a", "ab"

// Or

stream
    .filter(Predicates.grep("a"))
    .forEach(System.out::println); // prints "a", "ab"
```
