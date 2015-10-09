# reverse

#### Synopsis

Reverse elements in a stream.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

XStream.unixify(stream)
   .reverse()
   .to(stdOut()); // prints "b", "a"

// Or

XStream.from(stream)
   .pipe(reverse())
   .to(stdOut()); // prints "b", "a"
```