mangoo I/O ships with a number of default templates for displaying error messages. The following error types are covered:

```
400 - Bad Request
401 - Unauthorized
403 - Forbidden
404 - Not Found
500 - Internal Server Error
```

These templates can be overwritten, by placing a defaults folder in your application src/main/resources/templates folder.

```
templates/
    defaults/
        400.html
        401.html
        ...
```

Please note, that the filenames has to match the pre-defined templates and the suffix has to be "html". The templates must only contain html code.

