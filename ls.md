# ls

#### Synopsis

Create a UStream with file names of a given directory.

#### Example

```java
// Create a UStream with file names of the current directory
UStream<String> filesInCurrentDirectory = UStream.ls();

// Create a UStream with file names of the "/home/benas" directory
UStream<String> filesInHomeDirectory = UStream.ls("/home/benas");
```