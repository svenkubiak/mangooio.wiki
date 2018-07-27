Consider for example the following POJO.

```java
package models;

public class Person {
    private String firstname;
    private String lastname;
    private int age;

    public Person(String firstname, String lastname, int age) {
        this.firstname = firstname;
        this.lastname = lastname;
        this.age = age;
    }

    public String getFirstname() {
        return firstname;
    }

   public String getLastname() {
       return lastname;
    }

    public int getAge() {
        return age;
    }
}
```

To create a new person object and send it as a response you can simply can do this in a controller

```java
package controllers;

import io.mangoo.routing.Response;
import models.Person;

public class JsonController {
    public Response render() {
        Person person = new Person("Peter", "Parker", 24);
        return Response.withOk().andJsonBody(person);
    }
}
```

The output of the response will look as follows

```json
{
    "firstname" : "Peter",
    "lastname" : "Parker",
    "age" : 24
}
```



