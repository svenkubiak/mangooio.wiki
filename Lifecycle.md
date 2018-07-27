In some cases it is useful to hook into the startup process of a mangoo I/O application \(e.g. for starting a database connection\). For this cases mangoo I/O offers the Lifecycle class, which can be found in the /conf package of your application.

```java
package conf;

import com.google.inject.Singleton;
import io.mangoo.interfaces.MangooLifecycle;

@Singleton
public class Lifecycle implements MangooLifecycle {

    @Override
    public void applicationInitialized() {
        // Do nothing for now
    }

    @Override
    public void applicationStarted() {
        // Do nothing for now
    }

    @Override
    public void applicationStopped() {
        // Do nothing for now
    }
}
```

The Lifecycle class doesn’t have to be named “Lifecycle”, but the class must implement the MangooLifecycle interface and you have to bind the implementation using Google Guice in your Module class. The Module class is also located in the /conf package in your application.

The Module class class can also hold other [custom Google Guice bindings](https://github.com/google/guice/wiki/GettingStarted).

```java
package conf;

import io.mangoo.interfaces.MangooLifecycle;

import com.google.inject.AbstractModule;
import com.google.inject.Singleton;

@Singleton
public class Module extends AbstractModule {
    @Override
    protected void configure() {
        bind(MangooLifecycle.class).to(Lifecycle.class);
    }
}
```