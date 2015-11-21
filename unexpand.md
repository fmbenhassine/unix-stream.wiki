# unexpand

#### Synopsis

Replaces spaces with tabs in a stream of Strings.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a b", "b  c");

UnixStream.unixify(stream)
   .unexpand()
   .to(stdOut()); // prints "a\tb", "b\t\tc"

// Or

UnixStream.from(stream)
   .pipe(unexpand())
   .to(stdOut()); // prints "a\tb", "b\t\tc"

// Or

stream
    .map(Functions.unexpand())
    .forEach(System.out::println); // prints "a\tb", "b\t\tc"
```
