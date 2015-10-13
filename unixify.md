# unixify

#### Synopsis

Create a UStream from the given stream.

#### Example

```java
Stream<String> stream = Stream.of("a", "b");
UStream.unixify(stream)
       .to(stdOut()); //prints "a", "b"
```