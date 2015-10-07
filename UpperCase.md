# UpperCase

#### Synopsis

Transforms a String to uppercase.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of("a", "B");
UpperCase upperCase = new UpperCase();

upperCase.apply(stream).forEach(System.out::println);// prints "A", "B"