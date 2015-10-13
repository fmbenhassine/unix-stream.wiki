# cat

#### Synopsis

Create a UStream from the standard input or a file.

#### Example

```java
// create an infinite UStream from the standard input
UStream<String> stdin = UStream.cat(); 

// create a XStream of lines from the file named "input.txt"
UStream<String> lines = UStream.cat("input.txt"); 
```
