mangoo I/O allows you to retrieve an authenticity token for protection against CSRF. You can either obtain a prefilled hidden input field or the token itself.

To get a prefilled hidden input field for usage in forms, use the following tag in your template

```
<@authenticityForm/>
```

To get the token for usage in links, etc., use the following tag in your template

```
<@authenticity/>
```

If used directly with a link the token has to be passed as a request parameter as follows

```
https://www.example.com/?authenticity=<@authenticity/>
```

If you use either the form or the token you can check the token in your controller, or better, before you controller or method is executed. mangoo I/O offers a filter for checking the correctness of the token. Just add the following filter to your controller class or method.

```
FilterWith(AuthenticityFilter.class)
```

If the token is invalid the request will be redirected to the default 403 Forbidden page.