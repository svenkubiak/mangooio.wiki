mangoo I/O comes with two authentication implementations out of the box: HTTP Basic authentication and build-in functionalities for for authentication.

## Basic authentication

The HTTP Basic authentication in mangoo I/O is handled on a per controller method basis. This gives you the option to use different credentials on a method level. To add Basic authentication to your request, just add a username and password to the request in your routes.yaml as done in the following example:

```java
- method: GET
  url: /basicauth
  mapping: BasicAuthenticationController.basicauth
  username: foo
  password: $2a$12$Po56ZgZQgDEoK6nws6gaAuZriIwcFT1thEHq.N2T9wLdUnhmlLKxG
```

The password has to be set as a JBcrypt hashed value which has to be created via the mangoo I/O [Admin Tools](https://docs.mangoo.io/administration.html). Both Username and Password are mandatory values for the Basic authentication to work.

## Custom authentication

mangoo I/O supports you when a custom registration with a custom login process is required. Although mangoo I/O does not store any credentials or user data for you, it gives you some handy functions to make handling of authentication as easy as possible.

mangoo I/O offers the Authentication class which can be simply injected into a controller class.

```java
public Response login(Authentication authentication) {
    ...
    return Response.withOk();
}
```

The authentication uses BCrypt provided by jBCrypt for password hashing. This means, that you don’t have to store a salt along with the user data, just the hashed password. This hashed value can be created with the following method

```java
CodecUtils.hexJBcrypt(...);
```

After you have created the hash of the cleartext password of your user, you have to store it with your user data. mangoo I/O does not do that for you.

The Authentication class offers convenient functions to perform authentication. The main methods are

```java
getAuthenticatedUser()
validLogin(String username, String password, String hash)
logout()
remember(boolean remember)
```

To protect class and methods to require an authenticated user, mangoo I/O offers a predefined filter ready to use on controller classes or methods.

```java
@FilterWith(AuthenticationFilter.class)
```

Check the JavaDoc of the Authentication class to get more information on how the methods work. 

#### Two Factor Authentication

The Authentication class also provides some convinent methods for Two Factor Authentication which can be integrated into your authentication workflow. For example:

```java
validSecondFactor(String secret, int number)
```

## Authentication cookie versioning

There may be situations where you are required to invalidate the authentication cookie. For this situations, mangoo I/O offers you the ability of cookie versioning. Basically, cookie versioning is based on an additional number which is stored in the cookie. Once this number changes, the signing of the cookie fails and the user is required to create a new cookie by creating a new authentication. By default, this version number starts with 0. You can increase or change this number by setting the appropriate property in the application.yml.

```
auth:
  cookie:
      version : 1

```

Once you set this new version, the authentication cookie on the client side will be invalidated and the user gets a new authentication cookie with the new version once he signs in again.