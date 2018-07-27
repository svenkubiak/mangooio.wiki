# From 4.13.0 to 4.14.0
This is a drop-in replacement.
# From 4.12.0 to 4.13.0

Due to security concerns in regards to JWT, refactorings where required that break API compatability.

The application won't start if either a 512 Bit application secret is set or the following configuration values have a 512 Bit secret:

```
 session:
    cookie:
       signkey: ...
       encryptionkey: ...

 flash:
    cookie:
       signkey: ...        
       encryptionkey: ...

 authentication:
     cookie:
         signkey : ...      
         encryptionkey: ...
```

Please note, that starting with this version all values for the above cookies are encrypted by default.

# From 4.11.0 to 4.12.0

This is a drop-in replacement.

# From 4.10.0 to 4.11.0

This is a drop-in replacement.

# From 4.9.0 to 4.10.0

Required refactoring in the configuration lead to renaming of some configuration values.

Previously the session cookie was configured

```
cookie:
  name: ...
  encrypt: ...
```

This has been refactored to

```
session:
  cookie:
    name:
    encrypt: ..
```

Previously the authentication cookie was configured

```
auth:
  cookie:
    name: ...
    encrypt: ...
```

This has been refactored to

```
authentication:
  cookie:
    name: ...
      encrypt: ...
```

# From 4.8.0 to 4.9.0

This is a drop-in replacement.

# From 4.7.0 to 4.8.0

This is a drop-in replacement.

# From 4.6.0 to 4.7.0

This is a drop-in replacement.

# From 4.5.0 to 4.6.0

There was a required refactoring of the authentication class. Previously, the validLogin method did also execute the actual login. This has been removed and now the newly created login method has to be performed to actually do the login.

Additionally some dependencies where challenged and removed. So you might see some red flags, when using dependencies that where shipped with mangoo I/O.

# From 4.4.0 to 4.5.0

This is a drop-in replacement.

# From 4.3.0 to 4.4.0

This is basically a drop-in replacement. However, there have been some required refctorings on the Utility class. The RequestUtils and the TwoFactorUtils have been refactored and now sit in the helper package. To avoid concurrency issues these classes can not be accessed in a static way anymore and need to be injected.

# From 4.2.0 to 4.3.0

This is a drop-in replacement.

# From 4.1.0 to 4.2.0

This is a drop-in replacement.

# From 4.0.0 to 4.1.0

This is a drop-in replacement.

