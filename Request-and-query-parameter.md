
mangoo I/O makes it very easy to handle request or query parameter. Lets imagine you have the following mapping in your Routes class.

```
- method: GET
  url: /user/{id}
  mapping: ApplicationController.index
```

Note the {id} in the URL, that defines that this part of the URL is a request parameter.

Now lets imagine you execute the following request

```
/user/1?foo=bar
```

For this example we are also adding a query parameter.

To access both the request and query parameter, you can simply add the names of the parameters along with the required data type to your controller method

```java
public Response index(int id, String foo) {
    //Do something useful with id and foo
    return Response.withOk();
}
```

mangoo I/O will automatically convert the passed parameters into your required data types based on their names.

The following method parameters are available in mangoo I/O controller methods by default and can be used as a request or query parameter.

```
String
Integer/int
Float/float
Double/double
Long/long
LocalDate
LocalDateTime
```

Double and Float values are always passed with “.” delimiter, either if you pass the query or request parameter with “,” delimiter.

All parameters are parsed case-sensitive, which means, that if you have a method parameter “localDateTime” you have to map the request parameter in your routes.yaml accordingly, e.g. /foo/{localDateTime}.

LocalDate is parsed as

```
ISO_LOCAL_DATE "yyyy-MM-dd"
```

and LocalDateTime is parsed as

```
ISO_LOCAL_DATE_TIME "yyyy-MM-ddThh:mm:ss"
```

The following classes can also be used directly in controller methods, but can not be used as a request or query parameter

```
Request
Session
Form
Flash
Authentication
```

It will be explained how this classes can be used in the next chapters.

