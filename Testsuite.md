manoo I/O uses a TestSuite for all unit testing. This concept allows you to start the framework once, execute all unit test and shut the framework down afterwards. For using a TestSuite you need an entry-point for the execution which extends the MangooRunner interface.

```java
package io.mangoo;

import io.mangoo.test.MangooRunner;

public class TestSuite extends MangooRunner {
}
```

This just needs to be an empty class for telling Maven to use this Suite when tests are executed. You can, of course, use this class to setup your unit tests, like starting an in-memory database, etc.

Additionally the following plugin with the following configurtion needs to be added to your pom.xml to make Maven aware of your TestSuite class.

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
         <includes>
             <include>**/*TestSuite.java</include>
         </includes>
    </configuration>
</plugin>
```

By convention, the above TestSuite will execute all tests that ends with “\*Test” in their class name. Make sure to follow this convention, otherwise your tests will not be executed.

