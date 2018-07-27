mangoo I/O comes with a ready-to-use Maven archetype, to get your first application started in no time. To create your first application execute the following Maven command:

```bash
mvn archetype:generate -DarchetypeGroupId=io.mangoo -DarchetypeArtifactId=mangooio-maven-archetype -DarchetypeVersion=4.11.0
```

You will be prompted for a group and artifact id. You also have to set an application name and an application secret. Make sure your secret is “secure”, as some functions, like session- and authentication-cookies rely on it. Please note, that the application secret has to be at least 32 characters as mangoo I/O enforces strong cryptography \(e.g. AES256\)

Once the archetype generation is finished, change in your newly created project directory and execute the following command:

```bash
mvn clean package
```

Once the compilation is finished, you can start the development \(dev\) mode, by executing the following maven command

```bash
mvn mangooio:run
```

Once Maven has downloaded all required dependencies you should see the mangoo I/O logo showing you that your new application has started successfully in dev mode.

```bash
                                            _____     ______  
                                           |_   _|   / / __ \ 
  _ __ ___   __ _ _ __   __ _  ___   ___     | |    / / |  | |
 | '_ ` _ \ / _` | '_ \ / _` |/ _ \ / _ \    | |   / /| |  | |
 | | | | | | (_| | | | | (_| | (_) | (_) |  _| |_ / / | |__| |
 |_| |_| |_|\__,_|_| |_|\__, |\___/ \___/  |_____/_/   \____/ 
                         __/ |                                
                        |___/                                                                
https://mangoo.io | @mangoo_io | 1.0.0

mangoo I/O application started @127.0.0.1:8080 in 442 ms in dev mode. Enjoy.
```

Whenever you see the mangoo I/O logo your application has started successfully. Otherwise you will see an error, showing you what went wrong when mangoo I/O tried to start.

Now open your default web browser an say hello to your first mangoo I/O application by opening the following URL:

```
http://localhost:8080
```

#### Using hot-compiling in dev mode

When in dev mode mangoo I/O supports hot-compiling. This means, that when you change a source file in your IDE of choice the changes are available more or less instantly \(in most cases in less than a second\). As mangoo I/O relies on Java 8, it is important that the files are compiled with the correct flags specific to Java 8. To be more precise, mangoo I/O relies on the parameter flag that enables easy lookup of method parameters.

If you are using **Eclipse**, please make sure that you have checked the following option:

```
Settings -> Compiler -> Check "Store information about method parameter (usable via reflection)"
```

If you are using **IntelliJ**, please make sure that you have checked the following option:

```
Settings -> Java Compiler -> Add additional line parameters: -> "-parameters" (without the quotes)
```

If you don’t do this, mangoo I/O won’t pass request parameters to your controller and they will be passed as "null" when in dev mode and compiled and used within your IDE.

**This is only required in dev mode, as compilation in all other modes is done via Maven and the correct flags are set via the Maven compiler plugin.**

