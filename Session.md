With a Shared nothing architecture in place mangoo I/O uses a so called client-side session. This means, that all information for a specific user is stored on the client-side inside a cookie. The big advantage of this concept is, that you can scale your application very easy. The downside of this architecture is, that you can only store limited data in the cookie \(around 4k of data\).

To make use of the mangoo I/O session, you can just pass the Session class into your controller method.

```java
package controllers;

import io.mangoo.routing.Response;
import io.mangoo.routing.bindings.Session;

public class SessionController {
    public Response session(Session session) {
        session.add("foo", "this is a session value");
        return Response.withOk().andEmptyBody();
    }
}
```

The Session class offers you some convenient methods for adding, deleting or completly erasing session data.

By default the session cookie has a lifespan of one day \(86400 seconds\). This, a long with the name of the cookie, can be configure using the following properties in the application.yaml

```
cookie:
  expires  : 86400
  name     : My-Session
```

## Session cookie versioning

As mentioned, the session data is stored at the client side in a cookie.

There may be situations where you are required to invalidate this cookie at the client side. For this situations, mangoo I/O offers you the ability of cookie versioning. Basically, cookie versioning is based on an additional number which is stored in the cookie. Once this number changes, the signing of the cookie fails and the user is required to create a new cookie by creating a new session. By default, this version number starts with 0. You can increase or change this number by setting the appropriate property in the application.yml.

```
application:
      cookie:
          version : 1
```

Once you set this new version, the session cookie on the client side will be invalidated and the user gets a new session cookie with the current version.


