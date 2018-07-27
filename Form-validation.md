Lets image you have the following form in a template

```HTML
<form method="/save" method="post">
    <input type="text" name="firstname" />
    <input type="text" name="lastname" />
    <input type="text" name="email" />
</form>
```

No lets imagine that you want to validate, that the firstname and lastname from the request is not empty. mangoo I/O offers some convenient functions to validate the submitted values.

```java
public Response form(Form form) {
    form.validation().email("email");
    form.validation().required("firstname");
    form.validation().required("lastname");

    if (form.isValid()) {
        //Handle form
    }
    ...
}
```

With the form class you can check if a field exists, check an eMail address, etc. The hasErrors\(\) method shows you if the form is valid and can be handled or not.

mangoo I/O supports the following validations out-of-the-box

* Required
* Minimum
* Maximum
* Match \(case-insensitive\)
* Exact match \(case-sensitive\)
* E-Mail
* IPv4
* IPv6
* Range
* Regular expression
* Numeric

There are also additional validation that can be bound to a specific form field but validate a given value rather than the actual form value.

* Validate true
* Validate false
* Validate Null
* Validate not Null

These functions can, e.g., be used to check if a username exists and pass an error message to the appropriate form field.