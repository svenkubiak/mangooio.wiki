All configuration values in the application.yaml configuration file can be encrypted using AES256 encryption. The values will be decrypted once the application starts an will be kept decrypted in-memory as long as the application runs.

In order to use encryption of config values you need a masterkey (Password) which has to reside outside of the application. Because it does not make sense to have the encrypted values a long with the passowrd in one file.

The masterkey needs to be either retrieved from a file, which can be setup in your application.yaml, or directly passed to the application via a JVM argument.

```
application:
    masterkeyfile: /path/to/masterkey/pwd.txt 
```

```
... -Dmasterkey=mypassword
```

Either way, the master key has to be in plain text.

To place an encrypted value in the application.yaml you have to set the encryption value into a specific pattern, as follows:

```
application:
   db:
        username: cryptex[...]
        password: cryptex[...]
```

The value within the brackets has to be the AES encrypted value. Please note, that there is not "t" and the end as this is related to [Cryptex](https://en.wikipedia.org/wiki/Cryptex).

It is recommended to use the build-in encryption functions to create the encrypted values, see [admin interface tools page](https://docs.mangoo.io/administration.html).

