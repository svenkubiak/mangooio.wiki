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

## OAuth

mangoo I/O supports authentication with OAuth for Twitter, Google and Facebook in a fluent way. You may know this feature as “Sign in with …”. The OAuth feature integrates smoothly in the previously mentioned Authentication class.

#### Preconditions

In order to start an implementation for OAuth with mangoo I/O you first need an application key and an application secret. Check the developer pages for Twitter, Google and Facebook on how to create an app and get the required informations. Once you have the key and secret simply add it to you application.yml

```
default:
  application:
    ...

  oauth:
    twitter:
        key       : ###
        secret    : ###
        callback  : http://localhost:8080/authenticate?oauth=twitter
    google:
        key       : ###
        secret    : ###
        callback  : http://localhost:8080/authenticate?oauth=google
    facebook:
        key       : ###
        secret    : ###
        callback  : http://localhost:8080/authenticate?oauth=facebook
```

There is a third required configuration, which you have to defined yousrelf. This is the callback property which defines the URL where you do the actual authentication and the login of your user.

As OAuth authentication integrates into mangoo I/O authentication mechanism, you can combine “normal” authentication and OAuth authentication.

#### Setting the filters

When working with OAuth authentication in mangoo I/O you have to user two filters: OAuthLoginFilter and OAuthCallbackFilter. We’ll start with the OAuthLoginFilter.

Let’s imagine that you have a login page where the user can click on a link to open a registration page and login with his account or via OAuth to a supported mangoo I/O OAuth provider. Let’s assume, that this page is available via /login and maps to a method in a controller controller

```java
@FilterWith(OAuthLoginFilter.class)
public Response login() {
  return Response.withOk();
}
```

As you can see, the method is annotated with the OAuthLoginFilter and does nothing fancy – just rendering a template. To enable your user to start an OAuth authentication, create a link to the same login with a query parameter set to the OAuth provider name.

If the user clicks on one of the links, the filter intercepts the link and starts a simple redirect to the OAuth provider to start the OAuth authentication.

After the user has done the authentication at the OAuth provider, he has to return to your page somehow. This is where the callback property comes in place. The callback URL is passed, when the user is previously redirected so the OAuth service does now where to send the user, once OAuth authentication is complete.

Let’s assume, that the /authentication URL maps to a method in a controller.

```java
@FilterWith(OAuthCallbackFilter.class)
public Response authenticate(Authentication authentication) {
  if (authentication.hasAuthenticatedUser()) {
    OAuthUser oAuthUser = authentication.getOAuthUser();
    if (oAuthUser != null) {
      String response = oAuthUser.getOAuthReponse();
      String id = oAuthUser.getId();
      String username = oAuthUser.getUsername();
      String picture = oAuthUser.getPicutre();
    }

    ...

    authentication.login(username, false);

    return Response.withRedirect("/");
  }

  return Response.withRedirect("login");
}
```

As you can see the authentication method calls the same method \(hasAuthenticatedUser\) as the normal authentication process. If your user authenticated successfully via OAuth you also have an additional object called OAuthUser in the authentication class. If the authentication via OAuth fails or the user did not login via OAuth the OAuthUser object is null.

The OAuthUser is prefilled with some generic information that all supported mangoo I/O OAuth provider support. Please note, that email is not one of this property. Thus, you have to ask the user for the email address if you require this information management by storing the OAuth id of the user along with the OAuth provider \(@twitter, @goolge or @facebook\). But how you handle this is completely up to you.

You can also access the original OAuthResponse by calling the appropriate getter which gives you a string representation of the JSON reponse from the OAuth provider.