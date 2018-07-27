
As an additional feature on the request object, you can validate incoming parameters.

```java
public Response index(Request request) {
  request.expectValue("bar");
  request.expectEmail("foo");

  if (request.isValid()) {
     //Handle request
  } else {
     //Do nothing
  }
  ...
}
```

With this validation you can check an incoming request and return specific error messages, for e.g. as JSON.

```java
public Response index(Request request) {
  request.expectValue("bar");
  request.expectEmail("foo");

  if (request.isValid()) {
     //Handle request
  } else {
     return Response.withBadRequest()
        .andJSONBody(request.getErrors());
  }
  ...
}
```



