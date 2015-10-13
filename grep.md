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

UStream.unixify(stream)
   .grep("a")
   .to(stdOut()); // prints "a", "ab"

// Or

UStream.from(stream)
   .pipe(grep("a"))
   .to(stdOut()); // prints "a", "ab"
```