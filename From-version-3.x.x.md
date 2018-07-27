# From 3.x.x to 4.0.0

mangoo I/O 4.0.0 is a major release and contains code that will break API compatibility. These are the changes you need to consider when upgrading to version 4.0.0:

* All @depracted classes and methods have been removed
* A new method in the MangooLifecycle interface has been added

**Changes in routes.yaml**  
The syntax of the routes.yaml file has been updated to add more flexibility to the creating of routes. The new syntax requires the routes file to start with the following line:

```
routes:
```

Also each route has a new syntax. Here is an example

```
- method: GET
  url: /
  mapping: ApplicationController.index
```

Click [here](https://docs.mangoo.io/routing.html) for the complete documentation on the new routes syntax.

**Changes to application.conf \(1\)**  
As a new AJP connector has been added, the configuration for the listening host and port has been changed. The new syntax is as follows:

```
default:
    connector:
        http:
            host      : localhost
            port      : 9898
        ajp:
            host      : localhost
            port      : 9899
```

Click [here](https://docs.mangoo.io/configuration.html) for the complete documentation on the new application properties. Also see the updated overview of the [default configuration values](https://docs.mangoo.io/default-values.html).

**Changes to application.conf \(2\)**  
Encryption with AES256 is now enforced, which requires you to set an application secret with at least 32 characters.

**Changes to application.conf \(3\)**  
The basic authentication for the Admin UI has been updated. The password now has to be configured as an JBcrypt hased value. Hint: You can create a hashed value using the [Admin UI](https://docs.mangoo.io/administration.html).

# From 3.8.0 to 3.9.0

This is a drop-in replacement.

# From 3.7.0 to 3.8.0

This is a drop-in replacement.

# From 3.6.0 to 3.7.0

This is a drop-in replacement.

# From 3.5.0 to 3.6.0

This is a drop-in replacement.

# From 3.4.0 to 3.5.0

This is a drop-in replacement.

# From 3.3.0 to 3.4.0

This is a drop-in replacement.

# From 3.2.0 to 3.3.0

This is basically a drop-in replacement. However, this release fixes a bug with the WebRequest, WebResponse and WebBrowser classes which were integrated from the test project in the 3.0.0 release. If you have used this classes \(which probably failed due to the bug\) I have bad news. As the bug was so major, these utility classes have been removed from the core and are now back in the test project.

# From 3.1.0 to 3.2.0

This is a drop-in replacement.

# From 3.0.0 to 3.1.0

There have been last minute changes on the Scheduler. If you are using the scheduler in manual mode \(e.g. starting and stopping the scheduler manualy\), then your need to catch the newly thrown exceptions from the scheudler class on some methods. Otherwise version 3.1.0 is a drop in replacement. If you have previously used the mailer extension to send emails from mangoo I/O, I have good news for you. Sending e-mails has been re-integrated into mangoo I/O but in a more fluent way than before. Check out the documentation on [how to send e-mails](https://docs.mangoo.io/sending-emails.html).