# LowerCase

#### Synopsis

Transforms a String to lower case.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("A", "b");

XStream.unixify(stream)
   .lowercase()
   .to(stdOut()); // prints "a", "b"

// Or

XStream.from(stream)
   .pipe(lowercase())
   .to(stdOut()); // prints "a", "b"