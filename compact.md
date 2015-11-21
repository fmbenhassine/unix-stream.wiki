# compact

#### Synopsis

Compacts a String by removing all white spaces and tabs.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a  b", "c\td");

UnixStream.unixify(stream)
   .compact()
   .to(stdOut()); // prints "ab", "cd"

// Or

UnixStream.from(stream)
   .pipe(compact())
   .to(stdOut()); // prints "ab", "cd"

// Or

stream
  .map(Functions.compact())
  .forEach(System.out::println); // prints "ab", "cd"
```
