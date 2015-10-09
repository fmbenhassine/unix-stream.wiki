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

XStream.unixify(stream)
   .cut(";",2)
   .to(stdOut()); // prints "b", "d"

// Or

XStream.from(stream)
   .pipe(cut(";",2))
   .to(stdOut()); // prints "b", "d"
```
