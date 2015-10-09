# Dos2Unix

#### Synopsis

Replaces Windows line separators (CRLF) by Unix line separators (LF).

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a\r\n", "b\r\nc\r\n");

XStream.unixify(stream)
   .dos2unix()
   .to(stdOut()); // prints "a\n", "b\nc\n"

// Or

XStream.from(stream)
   .pipe(dos2unix())
   .to(stdOut()); // prints "a\n", "b\nc\n"
```
