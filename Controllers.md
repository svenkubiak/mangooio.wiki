Every controller method, wether it renders a template, sends JSON or just returns a HTTP Status, must return a Response object. This is handled by using the Response class of mangoo I/O. Here is an example of how a controller method may look like.

```java
package controllers;

import io.mangoo.routing.Response;

public class ApplicationController {
    public Response index() {
        return Response.withOk().andContent("hello", hello);
    }
}
```

This controller method would lookup a method named corresponding file, which is by convention expected to be in the following path

```
/src/main/resources/templates/CONTROLLER_NAME/METHOD_NAME.ftl
```

or more concrete

```
/src/main/resources/templates/ApplicationController/index.ftl
```

With the previously mapped request in the routes.yaml file, a request to “/” will render the index.ftl template and send the template along with a HTTP Status OK to the browser.

