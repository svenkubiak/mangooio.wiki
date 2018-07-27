The HTTP Basic authentication in mangoo I/O is handled on a per controller method basis. This gives you the option to use different credentials on a method level. To add Basic authentication to your request, just add a username and password to the request in your routes.yaml as done in the following example:

```java
- method: GET
  url: /basicauth
  mapping: BasicAuthenticationController.basicauth
  username: foo
  password: $2a$12$Po56ZgZQgDEoK6nws6gaAuZriIwcFT1thEHq.N2T9wLdUnhmlLKxG
```

The password has to be set as a JBcrypt hashed value which has to be created via the mangoo I/O [Admin Tools](https://docs.mangoo.io/administration.html). Both Username and Password are mandatory values for the Basic authentication to work.