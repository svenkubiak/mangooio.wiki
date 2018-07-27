mangoo I/O offers the option to pass any configuration value as JVM arugment. In order to use this functionality, you need to set a specific value at the property in the application.yaml configuration file. See the following example:

```
application:
             foo:
                 bar: ${arg} 
```

This will tell mangoo I/O to look for a JVM argument in the form of 

```
-Dapplication.foo.bar=foobar
```

Retrieving a config value from a JVM argument will overwrite any other configuration value, as the JVM arguments have the highest priority.
