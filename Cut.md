# Cut

#### Synopsis

Splits a String by a delimiter and extract fields.

#### Parameters

| Name       | Type   | Mandatory | Default  | 
|:-----------|:------ |:--------- |:---------|
| delimiter  | String | Yes       |   N/A    |
| field      | int    | Yes       |   N/A    |

#### Example

```java
Stream<String> stream = Stream.of("a;b", "c;d");
Cut cut = new Cut(";",2);

cut.apply(stream).forEach(System.out::println);// prints "b", "d"
```
