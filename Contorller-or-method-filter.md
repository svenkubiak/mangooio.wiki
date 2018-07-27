As mentioned, a filter can be added to a controller class or method. If added to a controller class the filter will be exectued before every method in the class. If added to a method, the filter will only be executed before that method.

```java
package controllers;

import io.mangoo.annotations.FilterWith;
import io.mangoo.filters.AuthenticityFilter;
import io.mangoo.routing.Response;

@FilterWith(MyFilter.class)
public class MyController {

    public Response token() {
        return Response.withOk().andContent("foo", "bar");
    }

    @FilterWith(AuthenticityFilter.class)
    public Response valid() {
        return Response.withOk().andContent("foo", "bar");
    }
}
```

On the above example, the Filter MyFilter will be executed when the token\(\) and the valid\(\) method is called. The Filter AuthenticityFilter will also be called, when the valid\(\) method is called.

You can assign multiple filters to a controller or a method.

```java
@FilterWith({"MyFirstFilter.class, MySecondFilter.class"})
```

Filters are executed in order.