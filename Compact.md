# Compact

#### Synopsis

Compacts a String by removing white spaces.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a  b", "c\td");

XStream.unixify(stream)
   .compact()
   .to(stdOut()); // prints "ab", "cd"

// Or

XStream.from(stream)
   .pipe(compact())
   .to(stdOut()); // prints "ab", "cd"
```

