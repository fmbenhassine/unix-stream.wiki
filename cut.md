# cut

#### Synopsis

Splits a String by a delimiter and extract fields.

#### Parameters

| Name       | Type   | Mandatory | Default  |
|:-----------|:------ |:--------- |:---------|
| delimiter  | String | Yes       |   N/A    |
| field      | int    | Yes       |   N/A    |

#### Example

```java
Stream<String> stream = Stream.of("a;b", "c;d");

UnixStream.unixify(stream)
   .cut(";",2)
   .to(stdOut()); // prints "b", "d"

// Or

UnixStream.from(stream)
   .pipe(cut(";",2))
   .to(stdOut()); // prints "b", "d"

// Or

stream
    .map(Functions.cut(";", 2))
    .forEach(System.out::println); // prints "b", "d"
```
