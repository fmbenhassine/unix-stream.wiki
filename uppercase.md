# uppercase

#### Synopsis

Transforms a String to upper case.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "B");

UStream.unixify(stream)
   .uppercase()
   .to(stdOut()); // prints "A", "B"

// Or

UStream.from(stream)
   .pipe(uppercase())
   .to(stdOut()); // prints "A", "B"