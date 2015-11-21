# uppercase

#### Synopsis

Transforms a String to upper case.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "B");

UnixStream.unixify(stream)
   .uppercase()
   .to(stdOut()); // prints "A", "B"

// Or

UnixStream.from(stream)
   .pipe(uppercase())
   .to(stdOut()); // prints "A", "B"

// Or

stream
   .map(Functions.uppercase())
   .forEach(System.out::println); // prints "A", "B"
