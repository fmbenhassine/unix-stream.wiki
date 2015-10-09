# Uniq

#### Synopsis

Remove duplicates from a stream.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "a", "b");

XStream.unixify(stream)
   .uniq()
   .to(stdOut()); // prints "a", "b"

// Or

XStream.from(stream)
   .pipe(uniq())
   .to(stdOut()); // prints "a", "b"
```