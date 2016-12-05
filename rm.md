# rm

#### Synopsis

Remove files (silently).

#### Example

```java
// remove log files from home directory
UnixStream.find("/home", "*.log").forEach(UnixStream::rm); 
```
