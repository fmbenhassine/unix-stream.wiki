# ls

#### Synopsis

Create an XStream with file names of a given directory.

#### Example

```java
// Create an XStream with file names of the current directory
XStream<String> filesInCurrentDirectory = XStream.ls();

// Create an XStream with file names of the "/home/benas" directory
XStream<String> filesInHomeDirectory = XStream.ls("/home/benas");
```
