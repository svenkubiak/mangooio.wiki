To show an error in a template, simply check for an error on a spcific field

```
<#if form.hasError("myField")>
```

This is useful if you want to change the CSS style or display an error message when the submitted form is invalid.

To display a form specific error you can use the error method on a form field

```
${form.getError("myField")}
```

This will display e.g.

```
Firstname can not be blank
```

The error messages are defined in your messages.properties file \(or for each language\). There are some default error messages, but they can be overwritten with custom error messages.

If you overwrite a validation message you have to use the appropriate key in your messages file as follows:

```
validation.required={0} is required
validation.min={0} must be at least {1} characters
validation.max={0} can be max {1} characters
validation.exactMatch={0} must exactly match {1}
validation.match={0} must match {1}
validation.email={0} must be a valid eMail address
validation.ipv4={0} must be a valid IPv4 address
validation.ipv6={0} must be a valid IPv6 address
validation.range={0} must be between {1} and {2} characters
validation.url={0} must be a valid URL
validation.regex={0} is invalid
validation.numeric={0} must be an numeric value
```