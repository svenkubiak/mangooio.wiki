mangoo I/O relies on one configuration file for your hole application. The [YAML](https://de.wikipedia.org/wiki/YAML) based file application.yaml file is located in the src/main/resources folder, along with all other files that are not Java classes. You can add and customize settings, simply by adding a value in the application.yaml, for example

```
application:
      name   : myValue
```

There is a number of default property values which configure a mangoo I/O application. See [default values](https://docs.mangoo.io/default-values.html), for all configuration options and there default values.

Config values are accessed in your application with a dot-notation. If you have a config value like

```
application:
      minify:
           js    : true
           css   : true
```

this would be accessible by the following keys

```
application.minify.js
application.minify.css
```

To access configuration values you have two options for retrieving the Config class. You can either inject the Config class via constructor or member variable.

Injection via member variable

```java
@Inject
private Config config;
```

Injection via constructor variable (recommended)

```java
@Inject
private MyClass(Config config) {
    //do something
}
```

You can access a configuration value, either by a given key or predefined default keys from mangoo I/O.

```java
config.getString("application.minify.js");
config.getString(Key.APPLICATION_MINIFY_JS);
```

