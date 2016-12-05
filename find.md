# find

#### Synopsis

Create a UnixStream with files in a given directory.
This component looks for files by name using the [glob syntax](https://docs.oracle.com/javase/tutorial/essential/io/fileOps.html#glob).

#### Example

```java
// create an infinite UnixStream from the standard input
UnixStream<Path> logFiles = UnixStream.find("/home/benas", "*.log"); 
```
