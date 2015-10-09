# cat

#### Synopsis

Create a XStream from the standard input or a file.

#### Example

```java
// create an infinite XStream from the standard input
XStream<String> stdin = XStream.cat(); 

// create a XStream of lines from the file named "input.txt"
XStream<String> lines = XStream.cat("input.txt"); 
```
