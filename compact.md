# compact

#### Synopsis

Compacts a String by removing all white spaces and tabs.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a  b", "c\td");

UStream.unixify(stream)
   .compact()
   .to(stdOut()); // prints "ab", "cd"

// Or

UStream.from(stream)
   .pipe(compact())
   .to(stdOut()); // prints "ab", "cd"
```
