# unixify

#### Synopsis

Create a UnixStream from the given stream.

#### Example

```java
Stream<String> stream = Stream.of("a", "b");
UnixStream.unixify(stream)
       .to(stdOut()); //prints "a", "b"
```