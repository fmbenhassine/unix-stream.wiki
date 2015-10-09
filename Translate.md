# Translate

#### Synopsis

Replaces patterns with expressions in a stream of Strings.

#### Parameters

| Name        | Type   | Mandatory | Default  |
|:----------- |:------ |:--------- |:---------|
| regexp      | String | Yes       |   N/A    |
| replacement | String | Yes       |   N/A    |

#### Example

```java
Stream<String> stream = Stream.of("a", "ab");

XStream.unixify(stream)
   .tr("a", "b")
   .to(stdOut()); // prints "b", "bb"

// Or

XStream.from(stream)
   .pipe(tr("a", "b"))
   .to(stdOut()); // prints "b", "bb"
```
