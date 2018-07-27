To access a form submitted to a controller class, you can simply pass the mangoo I/O Form class. Here is an example of how this might look like

```java
public Response index(Form form) {
    ...
}
```

The Form class offers you convenient methods for accessing form values from your template.

```java
public Response index(Form form) {
    File file = form.getFile();
    List = form.getFiles();
    String firstname = form.get("firstname");
    ...
}
```

The Form class is only available if the request is mapped as a POST or PUT method, otherwise the Form class will be null.

The Form class is automatically available in the template so you don’t have to pass the class to your template when working in the template.

By default form values are not passed to a redirected request. In order to keep your form values, you have to call the keep method.

```java
form.keep()
```

This will tell mangoo I/O to store the form values if the request is redirect. This is useful if you have validation errors and want to keep valid form values.



