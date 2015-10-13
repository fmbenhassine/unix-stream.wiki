# concat

#### Synopsis

Create a UStream by concatenating two streams.

#### Example

```java
Stream<String> stream1 = Stream.of("a", "b");
Stream<String> stream2 = Stream.of("c", "d");

UStream.concat(stream1, stream2)
       .to(stdOut()); //prints "a", "b", "c", "d" 
```