# Sort

#### Synopsis

Sorts a stream in the natural order of its elements.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("b", "a", "c");

XStream.unixify(stream)
   .sort()
   .to(stdOut()); // prints "a", "b", "c"

// Or

XStream.from(stream)
   .pipe(sort())
   .to(stdOut()); // prints "a", "b", "c"
```
