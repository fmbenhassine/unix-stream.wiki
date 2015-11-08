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

UnixStream.unixify(stream)
   .head(1)
   .to(stdOut()); // prints "a"

// Or

UnixStream.from(stream)
   .pipe(head(1))
   .to(stdOut()); // prints "a"
```