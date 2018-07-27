Some times it can be useful to check how much time a request spends in the code, from the time the request comes in and the response is send. mangoo I/O offers you a specific header for this case, which is disabled by default. You can activate this header for eacht request by adding the timer attribute in your routes.yaml.

```
- method: GET
  url: /
  mapping: ApplicationController.index
  timer: true

```

This will add an additional X-Response-Header to the response.

```
X-Response-Header: 2 ms

```

This works for all mapped controller routes, except resources, websockets, binary content and server sent events.

