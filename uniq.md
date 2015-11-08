# uniq

#### Synopsis

Remove duplicates from a stream.

This is an alias for [distinct](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#distinct).

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "a", "b");

UnixStream.unixify(stream)
   .uniq()
   .to(stdOut()); // prints "a", "b"

// Or

UnixStream.from(stream)
   .pipe(uniq())
   .to(stdOut()); // prints "a", "b"
```