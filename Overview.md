### Key features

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

### Libraries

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

### Versioning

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