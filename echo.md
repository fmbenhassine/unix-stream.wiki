# echo

#### Synopsis

Create a UnixStream with the given input.

#### Example

```java
UnixStream.echo("hello world")
       .wc()
       .to(stdOut()); //prints 2
```