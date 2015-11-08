# ls

#### Synopsis

Create a UnixStream with file names of a given directory.

#### Example

```java
// Create a UnixStream with file names of the current directory
UnixStream<String> filesInCurrentDirectory = UnixStream.ls();

// Create a UnixStream with file names of the "/home/benas" directory
UnixStream<String> filesInHomeDirectory = UnixStream.ls("/home/benas");
```