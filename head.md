# head

#### Synopsis

Keeps the X first elements from a stream.

#### Parameters

| Name       | Type   | Mandatory | Default  |
|:-----------|:------ |:--------- |:---------|
| size       | int    | No        | 10       |

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

XStream.unixify(stream)
   .head(1)
   .to(stdOut()); // prints "a"

// Or

XStream.from(stream)
   .pipe(head(1))
   .to(stdOut()); // prints "a"
```
