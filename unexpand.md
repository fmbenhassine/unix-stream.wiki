# unexpand

#### Synopsis

Replaces spaces with tabs in a stream of Strings.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a b", "b  c");

UStream.unixify(stream)
   .unexpand()
   .to(stdOut()); // prints "a\tb", "b\t\tc"

// Or

UStream.from(stream)
   .pipe(unexpand())
   .to(stdOut()); // prints "a\tb", "b\t\tc"
```