# Unixify

#### Synopsis

Create a XStream from the given stream.

#### Example

```java
Stream<String> stream = Stream.of("a", "b");
XStream.unixify(stream)
       .to(stdOut()); //prints "a", "b"
```