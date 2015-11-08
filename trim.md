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
   .pipe(dos2unix())
   .to(stdOut()); // prints "a", "b c"
```