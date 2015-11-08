# sort

#### Synopsis

Sorts a stream in the natural order of its elements.

This is an alias for [sorted](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#sorted--).

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("b", "a", "c");

UnixStream.unixify(stream)
   .sort()
   .to(stdOut()); // prints "a", "b", "c"

// Or

UnixStream.from(stream)
   .pipe(sort())
   .to(stdOut()); // prints "a", "b", "c"
```