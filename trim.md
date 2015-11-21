# trim

#### Synopsis

Trims a String by removing *trailing* white spaces.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of(" a ", "  b c  ");

UnixStream.unixify(stream)
   .trim()
   .to(stdOut()); // prints "a", "b c"

// Or

UnixStream.from(stream)
   .pipe(trim())
   .to(stdOut()); // prints "a", "b c"

// Or

stream
    .map(Functions.trim())
    .forEach(System.out::println); // prints "a", "b c"
```
