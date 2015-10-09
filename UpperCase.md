# UpperCase

#### Synopsis

Transforms a String to upper case.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "B");

XStream.unixify(stream)
   .uppercase()
   .to(stdOut()); // prints "A", "B"

// Or

XStream.from(stream)
   .pipe(uppercase())
   .to(stdOut()); // prints "A", "B"