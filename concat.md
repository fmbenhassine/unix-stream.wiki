# Concat

#### Synopsis

Create a XStream by concatenating two streams.

#### Example

```java
XStream.concat(Stream.of("a", "b"), Stream.of("c", "d")).to(stdOut()); //prints "a", "b", "c", "d" 
```
