# nl

#### Synopsis

Print line numbers of a stream of Strings.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

UStream.unixify(stream)
   .nl()
   .to(stdOut()); // prints "1 a", "2 b"

// Or

UStream.from(stream)
   .pipe(nl())
   .to(stdOut()); // prints "1 a", "2 b"
```