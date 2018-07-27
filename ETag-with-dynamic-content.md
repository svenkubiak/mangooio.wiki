“ETag” or “entity tag” enables web application to make use of cached resources by allowing conditional requests from the client. This is widely used for static resources like CSS or JS files.

mangoo I/O offers this functionality for dynamic content as well. To make use of an entity tag, simply add the following method at the returning response in your controller method.

If you are using a front-end HTTP server, please check the documentation on how it handles ETag, as the popular nginx web server deliberately strips ETags once gzip is applied.

```java
public Response index() {
    return Response.withOk().andETag();
}
```

For more information on how ETag works, click [here](https://de.wikipedia.org/wiki/HTTP_ETag).

