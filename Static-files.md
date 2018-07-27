If you want to serve static files \(e.g. assets\) you can map those files from your routes.yaml. You can map either a specific file or a complete folder and all its sub-content.

```
- method: PATH
  url: /assets/

- method: FILE
  url: /robots.txt
```

The file or path mapping is bound to the src/main/resources/files folder in your application. The above mappings would server the following files accordingly.

```
/src/main/resources/files/robots.txt
/src/main/resources/files/assets/
```



