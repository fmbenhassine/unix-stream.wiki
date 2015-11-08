# reverse

#### Synopsis

Reverse elements in a stream.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

UnixStream.unixify(stream)
   .reverse()
   .to(stdOut()); // prints "b", "a"

// Or

UnixStream.from(stream)
   .pipe(reverse())
   .to(stdOut()); // prints "b", "a"
```