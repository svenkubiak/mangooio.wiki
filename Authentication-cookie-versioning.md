There may be situations where you are required to invalidate the authentication cookie. For this situations, mangoo I/O offers you the ability of cookie versioning. Basically, cookie versioning is based on an additional number which is stored in the cookie. Once this number changes, the signing of the cookie fails and the user is required to create a new cookie by creating a new authentication. By default, this version number starts with 0. You can increase or change this number by setting the appropriate property in the application.yml.

```
auth:
  cookie:
      version : 1

```

Once you set this new version, the authentication cookie on the client side will be invalidated and the user gets a new authentication cookie with the new version once he signs in again.

