# Compact

#### Synopsis

Trims a String by removing trailing white spaces.

#### Parameters

N/A

#### Example

```java
Stream<String> stream = Stream.of(" a ", "  c d  ");
Trim trim = new Trim();

trim.apply(stream).forEach(System.out::println);// prints "a", "c d"
```
