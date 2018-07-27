mangoo I/O uses Log4j2 for logging. If you are familiar with Log4j2, creating a new logger instance is trivial.

```java
import org.apache.logging.log4j.Logger;
import org.apache.logging.log4j.LogManager;
```

private static final Logger LOG = LogManager.getLogger\(MyClass.class\);  
You can configure your appenders in the log4j2.yaml file located in src/main/resources which is present by default if you created you project from the mangoo I/O archtype.

You can always use the default configuration options from log4j2 for loading the configuration file. However, mangoo I/O offers you an additional feature, specially when working with different environments. When mangoo I/O starts it will look for an environment specific log4j2 configuration file in the form of

```
log4j2.dev.yaml
```

This can of course be set for all modes, e.g. prod and test.

If mangoo I/O does not find such a file, it will fall back to the default configuration optionsconfiguration.html from log4j2.

