### Prerequisite

XStream requires a Java 1.8+ runtime.

### Build instructions

To build XStream from sources, you need to have git and maven installed and set up.

Please follow these instructions :

* `$>git clone https://github.com/benas/xstream.git`
* `$>mvn install`

### Maven usage

In order to use XStream in your maven based project, add the following dependency to your pom.xml :

```xml
<dependency>
    <groupId>io.github.benas</groupId>
    <artifactId>xstream</artifactId>
    <version>0.1</version>
</dependency>
```