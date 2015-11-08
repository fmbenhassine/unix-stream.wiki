# pwd

#### Synopsis

Create a UnixStream with the absolute path of the current directory.

#### Example

```java
UnixStream.pwd()
       .to(stdOut()); //prints for example : /home/benas
```