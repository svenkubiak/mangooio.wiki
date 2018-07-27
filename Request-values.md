
The request class is a special object which can be passed into a controller method. It enables you access to header and URL values a long with additional information about the request. To gain access to the request object, simply pass it to your controller method.

```java
public Response index(Request request) {
    //Do something useful with the request
    return Response.withOk();
}
```

The request class is also useful when you have multiple query or request parameter which you don’t all want to name in your controller method header. To access a query or request parameter simply call the getter for the parameter.

```java
public Response index(Request request) {
    String foo = request.getParameter("foo");
    return Response.withOk();
}
```



