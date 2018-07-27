Besides the controller class or method filter, there is a special filter which can be executed globally. This means, that this filter is called on every mapped request in the routes.yaml file for controller classes and methods. This is useful when you have to force the language for your application or if you have an application that does not have any public content and requires authentication for every request.

A global filter works similar to a controller or method filter, but the filter has to implement the MangooRequestFilter interface instead.

```java
import io.mangoo.interfaces.MangooRequestFilter;
import io.mangoo.routing.Response;
import io.mangoo.routing.bindings.Request;

public class MyGlobalFilter implements MangooRequestFilter {

    @Override
    public Response execute(Request request, Response response) {
        return response;
    }
}
```

After creating your global filter you need to bind the class in the Module.java file in order to let mangoo I/O know that there is a global filter.

```java
import com.google.inject.AbstractModule;
import com.google.inject.Singleton;

import filters.MyGlobalFilter;
import io.mangoo.interfaces.MangooLifecycle;
import io.mangoo.interfaces.MangooRequestFilter;

@Singleton
public class Module extends AbstractModule {
    @Override
    protected void configure() {
        bind(MangooRequestFilter.class).to(MyGlobalFilter.class);
    }
}
```

Please note that due to the purpose of a global filter, there can be only one global filter in your mangoo I/O application.