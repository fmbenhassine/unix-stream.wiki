# WordCount

#### Synopsis

Count words or lines in a stream.

#### Parameters

| Name       | Type             | Mandatory | Default            |
|:-----------|:---------------- |:--------- |:------------------ |
| type       | WordCount.Option | No        | WordCount.Option.W |

#### Example

```java
Stream<String> stream = Stream.of("a", "b c");

XStream.unixify(stream)
   .wc()
   .to(stdOut()); // prints 3

// Or

XStream.from(stream)
   .pipe(wc(L))
   .to(stdOut()); // prints 2
```