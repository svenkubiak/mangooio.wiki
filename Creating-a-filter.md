A controller or method filter must implement the MangooFilter interface.

```java
package mangoo.io.filters;

import io.mangoo.interfaces.MangooControllerFilter;
import io.mangoo.routing.bindings.Exchange;

public class MyFilter implements MangooFilter {

    @Override
    public Response filter(Request request, Response response) {
        //Do nothing for now
        return response;
    }
}
```

The main method of a filter is the execute method, which receives the request and response class from mangoo I/O. This classes give you a handy way of manipulating the response as it is passed to other filters and merged with the response of your controller, if you don’t end the request at some point in the filter.

All returned response object from your filter are passed to the next filter in the following order:

```
Global filter
Controller filters
Method filters
```

Only the header and content values are merged with the response object returned from your controller.  
Here is an example of the AuthenticityFilter which is used for the CSRF checks.

```java
public class AuthenticityFilter implements MangooControllerFilter {

    @Override
    public Response execute(Request request, Response response) {
        if (!request.authenticityMatches()) {
            return Response.withForbidden().andBody(Template.DEFAULT.forbidden()).end();
        }

        return response;
    }
}
```

As you can see in the example, you can change the status code, a long with the content of the response inside a filter. The end\(\) method tells mangoo I/O that i should end the response at this point and should not execute further filters or controllers.

Please note, that you always have to return the response object. Return null will result most certainly in an exception.

