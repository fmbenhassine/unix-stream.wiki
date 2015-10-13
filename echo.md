# echo

#### Synopsis

Create a UStream with the given input.

#### Example

```java
UStream.echo("hello world")
       .wc()
       .to(stdOut()); //prints 2
```