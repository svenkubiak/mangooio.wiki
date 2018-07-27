Development of mangoo I/O started in mid 2015 out of the interest on how difficult it would be to create an intuitive, developer friendly, full stack Java web framework from scratch.

After I had a fresh new breeze of Java development for the web with the [Play Framework](https://www.playframework.com/) \(Version 1\), contributions to the [Ninja Framework](http://www.ninjaframework.org/) and having seen a lot of cumbersome "Enterprise" applications, I thought it was time for yet another full stack Java web framework.

For me, developing mangoo I/O will always be about having a developer friendly, fluent and easy to understand web framework with a small learning curve for the Java ecosystem. Along with pure Java development, this will be the untouchable base line.

At its core, mangoo I/O is a classic MVC-Framework. The foundation of mangoo I/O is the high performant [Undertow web server](http://undertow.io/) from JBoss. On top of that, standard, production ready Java libraries are used - no reinventing of the wheel, no bytecode manipulation, no magic whatsoever.

The main reason for using Undertow was that it is based on non-blocking I/O in the form of XNIO. And although Undertow does support the servlet API, one is not bound to use it in any way, giving a Java developer the opportunity to work fully stateless and being independent to the servlet API.

## Key features

Here are some key features of mangoo I/O in a nutshell:

* Intuitive convention-over-configuration
* Highly scalable using a share-nothing stateless architecture
* Hot-Compiling development mode for high productivity
* Easy to use template engine
* Support for Web Sockets
* Support for Server-Sent Events
* Simple and self-explaining form handling and validation
* Plain scheduling for recurring tasks
* Fast and easy handling of JSON in- and output
* Strong cryptography and enforced security
* Build-in asset minification in development mode
* Flexible testing tools
* Build-in authentication utilities with Two-Factor-Authentication
* Support for OAuth with Twitter, Google and Facebook
* Simple Deployment and CI-Integration
* Cloud ready environment setup
* Preprocessor for LESS and SASS
* i18N Internationalization
* Any many more…

One main focus of mangoo I/O was to have a very good and well documented code base. Therefore, mangoo I/O is constantly checked against [SonarQube](http://www.sonarqube.org/) with a rule set of more than 1100 checks. Additionally each build is checked against [Loader.io](http://loader.io/) to ensure, that code changes do not decrease the framework performance.

## Libraries

Here are some used libraries and their purpose in mangoo I/O.

* [Maven](https://maven.apache.org/) – Dependency management, built-system, packaging
* [Undertow](http://undertow.io/) – Web Server
* [Google Guice](https://github.com/google/guice) – Dependency injection
* [Log4j 2](http://logging.apache.org/log4j/2.x/) – Logging
* [Ehcache](http://www.ehcache.org/) – Cacheing
* [Freemarker](http://freemarker.org/) – Template engine
* [Quartz Scheduler](http://www.quartz-scheduler.org/) – Scheduling
* [Boon JSON](https://github.com/advantageous/boon), [JSONPath](https://github.com/jayway/JsonPath) – Handling JSON
* [JUnit](http://junit.org/junit4/), [DocTester](http://www.doctester.org/), [Mockito](http://site.mockito.org/), [FluentLenium](https://github.com/FluentLenium/FluentLenium) – Testing
* [JBcrypt](http://www.mindrot.org/projects/jBCrypt/) – Strong hashing
* [Bouncy Castle](https://www.bouncycastle.org/) – Strong cryptography
* And many more …

## Versioning

mangoo I/O will be maintained under the Semantic Versioning guidelines as much as possible.

Releases will be numbered with the follow format:

```
major.minor.patch
```

And constructed with the following guidelines:

* Breaking backward compatibility bumps the major
* New additions without breaking backward compatibility bumps the minor
* Bug fixes and misc changes bump the patch

For more information on SemVer, please visit [http://semver.org/](http://semver.org/