mangoo I/O comes with a ready-to-use Maven archetype, to get your first application started in no time. To create your first application execute the following Maven command:

```bash
mvn archetype:generate -DarchetypeGroupId=io.mangoo -DarchetypeArtifactId=mangooio-maven-archetype -DarchetypeVersion=4.14.0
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

## Using hot-compiling in dev mode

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

## Structure of an application

If you have created a new mangoo I/O application via the maven archetype, this is the basic file structure of the application

```
.
├── pom.xml
└── src
    └── main
        ├── java
        │   ├── conf
        │   │   ├── Lifecycle.java
        │   │   ├── Module.java
        │   └── controllers
        │       └── ApplicationController.java
        └── resources
            ├── files
            │   ├── assets
            │   │   ├── javascripts
            │   │   ├── stylesheets
            |   |   ├── robots.txt
            ├── application.yaml
            ├── routes.yaml
            ├── log4j2.yaml
            ├── templates
            │   ├── ApplicationController
            │   │   └── index.ftl
            │   └── layout.ftl
            └── translations
                ├── messages.properties
                ├── messages_de.properties
                └── messages_en.properties
```

mangoo I/O has the following convention-over-configuration:

By convention the application **must** have a package src/main/java/conf with the following two classes

```
Lifecycle.java
Module.java
```

The Lifecycle class can be used for hooking into different framework startup processes. The Module class is used for your custom Google Guice bindings.

It is recommended to have the controllers in a controller package. However, this is not required as the mapping is done in the routes.yaml files and the package can be customized in your application.yaml configuration file.

#### Custom controller package

By default, mangoo I/O looks for the controller classes in the controllers packages. If you want to customize this behaviour, you have to set the appropriate property in your application.yaml file. See [default values](https://docs.mangoo.io/default-values.html) for more information on this.

The application must have also package src/main/resources with the following files and folders

```
/files
/templates
/translations
application.yaml
log4j2.yaml
routes.yaml
```

The /files folder contains all static files \(e.g. robots.txt or Javascript/Stylesheet assets\). The /templates folder contains all templates of your application.

By convention the /templates folder has a layout.ftl file which contains the basic layout of your application. Each controller class must have a \(case-sensitive\) corresponding folder inside the /templates folder, where the method name of each controller must equal the template name, ending with a .ftl suffix. If you are not rendering any template from your controller \(e.g. if you are just sending or recieving JSON\), than this is of course optional as no template is rendered.

The /translations folder contains all translation files of your application. Each file starts with “messages”, followed by a “\_” , the language shortcut and a .properties suffix. Even if you have no translations in your application, by convention, there has to be at least a messages.properties file in your /translations folder.

The routes.yaml file contains all of your mapped routes and their corresponding controllers and methods, assets, etc.

By convention you are required to have a application.yaml file, which contains all you application configurations. The log4j2.yaml file should contain all your logging configurations. This file is optional, but highly recommended. If you don’t provide a log4j2.yaml file, then Log4j2 will fallback to a default configuration provided with the Log4j2 base package.
