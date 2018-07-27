By convention, mangoo I/O offers three configuration modes: dev, test and prod. The dev mode is automatically activated when you start your mangoo I/O application with the Maven plugin for local development.

```
mvn mangooio:run

```

The test mode is automatically activated when executing unit test and the prod mode is activated by default when no other mode is given. You can overwrite this programatically, by setting a system property

```
System.setProperty("application.mode", "dev");

```

or by passing a system property to the executable JAR

```
... -Dapplication.mode=dev

```

**Mode specific configuration**

You can create mode specific configuration by prefixing a configuration value.

```
default:
    application:
        host       : localhost
        port       : 8080

test:
    application:
        port       : 10808

dev:
    application:
        port       : 2342

```

If no mode specific configuration is available, mangoo I/O will look up the default configuration. If mangoo I/O finds a environment specific value \(e.g. dev.application.port\), the value will overwrite the default value \(e.g. default.application.port\).

In other words, by convention all default values are for the prod mode and will be overwritten, when a mode specific value is found. 

