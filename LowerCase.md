# LowerCase

#### Synopsis

Transforms a String to lower case.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("A", "b");
LowerCase lowerCase = new LowerCase();

lowerCase.apply(stream).forEach(System.out::println);// prints "a", "b"