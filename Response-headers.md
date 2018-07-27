mangoo I/O ships with some predifined headers that are send with the response to the client. For example:
```
X-ContentType = nosniff
X-Frame-Options = DENY
```
These headers can customized through your application.yaml file using the appropriate config keys. Check the default values on how to set custom headers.