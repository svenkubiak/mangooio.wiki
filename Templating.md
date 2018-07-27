Templating in mangoo I/O is done using the [Freemarker Template Engine](http://freemarker.org/). In addition to the default functionalities of Freemarker, mangoo I/O also supports additional features from the [Freemarker Java 8 extension](https://github.com/amedia/freemarker-java-8).

If you have started with the archetype you will find the basic layout file called layout.ftl in the following folder


```
/src/main/resources/templates/layout.ftl

```

This file will work as a default layout for all templates that are created and mapped by your controllers. By convention mangoo I/O will lookup a template in the following way

```
/src/main/resources/templates/CONTROLLER_NAME/METHOD_NAME.ftl
```

## Custom Template Engine

mangoo I/O supports the usage of a custom template engine. To use a custom template engine, create a class in your project, implementing the TemplateEngine Interface.

```java
import java.util.Locale;
import java.util.Map;

import io.mangoo.exceptions.MangooTemplateEngineException;
import io.mangoo.i18n.Messages;
import io.mangoo.models.Subject;
import io.mangoo.routing.bindings.Flash;
import io.mangoo.routing.bindings.Form;
import io.mangoo.routing.bindings.Session;
import io.undertow.server.HttpServerExchange;

public class MyTemplateEngine implements TemplateEngine {

    @Override
    public String render(Flash flash, Session session, Form form, Messages messages, Subject subject,
            String templatePath, Map<String, Object> content, String path, Locale locale)
            throws MangooTemplateEngineException {
        // TODO Auto-generated method stub
        return null;
    }

    @Override
    public String render(String pathPrefix, String templateName, Map<String, Object> content)
            throws MangooTemplateEngineException {
        // TODO Auto-generated method stub
        return null;
    }

    @Override
    public String renderException(HttpServerExchange exchange, Throwable cause, boolean templateException)
            throws MangooTemplateEngineException {
        // TODO Auto-generated method stub
        return null;
    }

    @Override
    public String getTemplateName(String templateName) {
        // TODO Auto-generated method stub
        return null;
    }
}
```

As mangoo I/O uses the Google Guice provider functionality, you also need to tell mangoo I/O to uses the new template engine instead of the default one. Therefore, you need to add the following property in your application.yaml configuration file.

```
default:
    application:
        templateengine: com.mypackage.MyTemplateEngine
```

