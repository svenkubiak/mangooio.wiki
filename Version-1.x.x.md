### Version 1.3.2

Released at 19.11.2015

* Fixed NPE in maven plugin \(svenkubiak\)

### Version 1.3.1

Released at 25.10.2015

* Fixed bug that displayed the wrong previous firing time on @scheduler page \(svenkubiak\)
* Fixed bug in table that displayed schedule job on @scheduler page \(svenkubiak\)

### Version 1.3.0

* [\#73](https://github.com/svenkubiak/mangooio/issues/73) Added Basic HTTP authentication for administrative URLs \(svenkubiak\)
* [\#72](https://github.com/svenkubiak/mangooio/issues/72") Added @scheduler administrative URL \(svenkubiak\)
* [\#71](https://github.com/svenkubiak/mangooio/issues/71) Added autostart option to scheduler \(svenkubiak\)
* Code cleanup, refactorings and more javadoc \(svenkubiak\)
* Updated Documentation \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.0.Final -&gt; 1.3.3.Final
  * bcprov-jdk15on 1.52 -&gt; 1.53

### Version 1.2.0

Released at 17.10.2015

* [\#33](https://github.com/svenkubiak/mangooio/issues/33) Added Cookie versioning \(svenkubiak\)
* [\#57](https://github.com/svenkubiak/mangooio/issues/57) Added OAuth to authentication \(svenkubiak\)
* [\#61](https://github.com/svenkubiak/mangooio/issues/61) Move Body to Request \(svenkubiak\)
* [\#58](https://github.com/svenkubiak/mangooio/issues/58) Added @metrics administrative URL \(svenkubiak\)
* Added PUT and DELETE to MangooRequest in test utilities \(svenkuibiak\)
* Fixed typo in MangooRequestFilter interface \(svenkubiak\)
* Updated Documentation \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.2.12.Final -&gt;1.3.0.Final
  * quartz 2.2.1 -&gt; 2.2.2
  * jetty-websocket 8.1.17.v20150415 -&gt; 8.1.18.v20150929

### Version 1.1.4

Released at 04.10.2015

* Fixed bug when sending binary content \(svenkubiak\)
* ExceptionHandler now preserves root cause when exception occurs \(svenkubiak\)

### Version 1.1.3

Released at 21.09.2015

* [\#62](https://github.com/svenkubiak/mangooio/issues/62) Set default encoding \(UTF-8\) to form parsing \(svenkubiak\)
* [\#59](https://github.com/svenkubiak/mangooio/issues/59) Fixed a NPE when template exception was caught \(svenkubiak\)

### Version 1.1.2

Released at 17.09.2015

* Fixed a NPE when a Request object and JSON was required in a controller method \(svenkubiak\)
* Refactored dev mode exception template \(svenkubiak\)
* Fixed bug that did not show exception in frontend in dev mode \(svenkubiak\)
* Fixed typo in ContentType enum \(svenkubiak\)

### Version 1.1.1

Released at 15.09.2015

* Updated Documentation \(svenkubiak\)

### Version 1.1.0

Released at 14.09.2015

* Refactored RequestHandler \(svenkubiak\)
* Refactored EhCache to Guava Cache \(svenkubiak\)
* Added ETag support for dynamic content \(svenkubiak\)
* Added a method for adding a complete content map to a template \(svenkubiak\)
* Added administrative URLs @health, @routes, @cache and @config \(svenkubiak\)
* Updated Documentation \(svenkubiak\)
* [\#52](https://github.com/svenkubiak/mangooio/issues/52) Refactored filters \(svenkubiak\)
* [\#40](https://github.com/svenkubiak/mangooio/issues/40) Added handling of multiple parameters in controller method \(svenkubiak\)
* [\#39](https://github.com/svenkubiak/mangooio/issues/39) Added methods for parameter validation \(svenkubiak\)
* [\#37](https://github.com/svenkubiak/mangooio/issues/37) Added option to set the secure flag for session and auth cookie \(svenkubiak\)
* [\#35](https://github.com/svenkubiak/mangooio/issues/35) Added method for regular expression to validation \(svenkubiak\)
* [\#34](https://github.com/svenkubiak/mangooio/issues/34) Added LocalDate and LocalDateTime as request parameter \(svenkubiak\)
* [\#36](https://github.com/svenkubiak/mangooio/issues/36) Validation now works for numeric values \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * doctester-core 1.1.6 -&gt; 1.1.8
  * snakeyaml 1.15 -&gt; 1.16
  * junit-toolbox 2.1 -&gt; 2.2
  * undertow-core 1.2.9.Final -&gt; 1.2.12.Final

### Version 1.0.1

Released at 05.08.2015

* Fixed typo in archetype that prevented archetype from building \(svenkubiak\)

### Version 1.0.0

Released at 31.07.2015

* Initial release \(svenkubiak\)
