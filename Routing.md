One of the main pieces of a mangoo I/O application is the mapping of request URLs to controller classes and their methods. Whether you are rendering a template, sending JSON or just a HTTP 200 OK, every request has to be mapped. This mapping is done in the routes.yaml file, which you’ll find in the /src/main/resources folder of your application.

Please note, that the routes.yaml file has by convention to start with “routes:”.

Here is an example of how a routing might look like.

```
routes:
- method: GET
  url: /
  mapping: ApplicationController.index
```

This example maps a GET request to “/” to the index method of the ApplicationController class. Thus, when you open your browser and open the “/” of your application the index method in the ApplicationController class will be called.

You can use the following request methods to define your mappings

```
GET
POST
OPTIONS
PUT
HEAD
DELETE
PATCH
```

The underlying Undertow server handles all request by using non-blocking I/O. However, there might be situations where you need a long running request. To allow blocking in a request, simply at the blocking attribute to your request mapping.

```
- method: GET
  url: /
  mapping: ApplicationController.index
  blocking: true
```

Please note, that the blocking attribute is only available for the above mentioned request methods.

