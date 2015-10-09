# Expand

#### Synopsis

Replaces tabs with spaces in a stream of Strings.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a\tb", "b\t\tc");

XStream.unixify(stream)
   .expand()
   .to(stdOut()); // prints "a b", "b  c"

// Or

XStream.from(stream)
   .pipe(expand())
   .to(stdOut()); // prints "a b", "b  c"
```
