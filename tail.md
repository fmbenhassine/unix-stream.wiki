# tail

#### Synopsis

Keeps the X last elements from a stream.

#### Parameters

| Name       | Type   | Mandatory | Default  |
|:-----------|:------ |:--------- |:---------|
| size       | int    | No        | 10       |

#### Example

```java
Stream<String> stream = Stream.of("a", "b");

UStream.unixify(stream)
   .tail(1)
   .to(stdOut()); // prints "b"

// Or

UStream.from(stream)
   .pipe(tail(1))
   .to(stdOut()); // prints "b"
```