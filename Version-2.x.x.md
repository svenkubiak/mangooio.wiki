### Version 2.6.1

Released at 17.04.2016

* [\#163](https://github.com/svenkubiak/mangooio/issues/163) Fixed dependency cycle bug when using mangoo-test-utilities \(svenkubiak\)

### Version 2.6.0

Released at 15.04.2016

* Added option to encrypt configuration values \(svenkubiak\)
* Switched to default Java 8 Base64 Encoder/Decoder \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.19.Final -&gt; 1.3.21.Final
  * freemarker 2.3.23 -&gt; 2.3.24-incubating
  * pebble 2.2.0 -&gt; 2.2.1
  * hazelcast-client 3.6.1 -&gt; 3.6.2
  * boon-json 0.5.6.RELEASE -&gt; 0.5.7
  * fluentlenium-core 0.10.9 -&gt; 0.13.0
  * scripe-apis 2.4.0 -&gt; 2.5.2
  * scripe-core 2.4.0 -&gt; 2.5.2
  * zt-exec 1.8 -&gt; 1.9
  * dsituils 2.3.0 -&gt; 2.3.2
  * mockito 2.0.44-Beta -&gt; 2.0.46-Beta

### Version 2.5.1

Released at 20.03.2016

* Documentation fix

### Version 2.5.0

* [\#160](https://github.com/svenkubiak/mangooio/issues/160) Fixed ClassCastException in OAuthLoginFilter \(svenkubiak\)
* [\#159](https://github.com/svenkubiak/mangooio/issues/159) Added authenticity token and form for Pebble \(svenkubiak
* [\#154](https://github.com/svenkubiak/mangooio/issues/154) Added new exception handling for public API \(svenkubiak
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.15.Final -&gt; 1.3.19.Final
  * mockito 2.0.42-Beta -&gt; 2.0.44-Beta
  * pebble 2.1.0 -&gt; 2.2.0
  * scripe-apis 2.2.2 -&gt; 2.4.0
  * scripe-core 2.2.2 -&gt; 2.4.0
  * hazlecast-client 3.6 -&gt; 3.6.1
  * json-path 2.1.0 -&gt; 2.2.0
  * fleunt-hc 4.5.1 -&gt; 4.5.2

### Version 2.4.1

Released at 23.02.2016

* [\#157](https://github.com/svenkubiak/mangooio/issues/157) Fixed bug that prevented authentication wrong showing an error \(svenkubiak\)
* Added additional methods for mapping collections in JSONUtils \(svenkubiak\)

### Version 2.4.0

Released at 20.02.2016

* [\#154](https://github.com/svenkubiak/mangooio/issues/154) Added limit for max post size \(svenkubiak\)
* [\#146](https://github.com/svenkubiak/mangooio/issues/146) Updated to 2.x of Scribe OAuth library \(svenkubiak\)
* [\#145](https://github.com/svenkubiak/mangooio/issues/145) Added provider for TemplateEngine and second Template Engine Pebble \(svenkubiak\)
* [\#139](https://github.com/svenkubiak/mangooio/issues/139) Added utility methods for Two-Factor-Authentication \(svenkubiak, MrDunne\)
* [\#134](https://github.com/svenkubiak/mangooio/issues/134) Change documentation from ascidoc to MkDocs \(svenkubiak\)
* [\#138](https://github.com/svenkubiak/mangooio/issues/138) Added provider for cache \(svenkubiak\)
* [\#133](https://github.com/svenkubiak/mangooio/issues/137) SSE and WSS informations are now stored in cache \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Updated documentation \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.15.Final -&gt; 1.3.18.Final
  * mockito 2.0.40-Beta -&gt; 2.0.42-Beta
  * dsiutils 2.2.6 -&gt; 2.3.0
  * jersey-media-sse 2.22.1 -&gt; 2.22.2
  * snakeyaml 1.16 -&gt; 1.17
  * jetty-websocket 8.1.18.v20150929 -&gt; 8.1.19.v20160209

### Version 2.3.1

Released at 27.01.2016

* Fxed bug when config injector was initialized in application start \(svenkubiak\)

### Version 2.3.0

Released at 26.01.2016

* [\#126](https://github.com/svenkubiak/mangooio/issues/126) Added i18n cookie to LocaleHandler \(MrDunne\)
* [\#118](https://github.com/svenkubiak/mangooio/issues/118) Refactored request chaining for custom handlers \(svenkubiak, MarkVink\)
* [\#122](https://github.com/svenkubiak/mangooio/issues/122) Fixed inconsistency configuration controller package \(MrDunne\)
* [\#109](https://github.com/svenkubiak/mangooio/issues/109) Refactored Config \(svenkubiak\)
* [\#120](https://github.com/svenkubiak/mangooio/issues/120)Added getAcceptLangauge to Request \(MrDunne\)
* [\#121](https://github.com/svenkubiak/mangooio/issues/121) Updated readme \(MrDunne\)
* Added an option to add a custom cookie in test utilities request method \(svenkubiak\)
* Removed Mangoo.TEST enum in test utilities \(svenkubiak\)
* Removed cache provider \(svenkubiak\)
* Refactored LocaleHandler \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Updated documentation \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.12.Final -&gt; 1.3.15.Final
  * mockito 2.0.36-Beta -&gt; 2.0.40-Beta
  * dsiutils 2.2.5 -&gt; 2.2.6

### Version 2.2.0

Released at 10.01.2016

* [\#110](https://github.com/svenkubiak/mangooio/issues/110) Added X-Response-Header \(svenkubiak\)
* [\#108](https://github.com/svenkubiak/mangooio/issues/108) Refactored RequestHandler \(svenkubiak\)
* [\#98](https://github.com/svenkubiak/mangooio/issues/98) Improved RequestHandler \(svenkubiak\)
* Added LocalDateTime timestamp of application start \(svenkubiak\)
* Added new Benchmark project \(svenkubiak\)
* Improved application startup time \(svenkubiak\)
* Updated documentation \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.10.Final -&gt; 1.3.12.Final
  * bcprov-jdk15on 1.53 -&gt; 1.54
  * mockito 2.0.33-Beta -&gt; 2.0.36-Beta

### Version 2.1.0

Released at 21.12.2015

* [\#103](https://github.com/svenkubiak/mangooio/issues/103) Fixed bug when cookie encryption was enabled \(svenkubiak\)
* [\#102](https://github.com/svenkubiak/mangooio/issues/102) Made Cache eviction configurable \(svenkubiak\)
* [\#101](https://github.com/svenkubiak/mangooio/issues/101) Fixed keys in archetype \(MarkVink\)
* [\#97](https://github.com/svenkubiak/mangooio/issues/97) Fixed incorrect Form documentation \(svenkubiak, MarkVink\)
* [\#95](https://github.com/svenkubiak/mangooio/issues/95) Added new @memory administrative URL \(svenkubiak\)
* [\#94](https://github.com/svenkubiak/mangooio/issues/94) Added new @system administrative URL \(svenkubiak\)
* [\#93](https://github.com/svenkubiak/mangooio/issues/93) Improved DispatcherHandler/RequestHandler \(svenkubiak\)
* Updated documentation \(svenkubiak, MarkVink\)
* Version bumps \(svenkubiak\)
  * log4j 2.4.1 -&gt; 2.5
  * mockito 2.0.31-Beta -&gt; 2.0.33-Beta

### Version 2.0.2

Released at 17.12.2015

* [\#91](https://github.com/svenkubiak/mangooio/issues/91) Added numeric validation \(svenkubiak\)
* [\#90](https://github.com/svenkubiak/mangooio/issues/90) Added JSONUtils for custom serialization with annotations \(svenkubiak\)
* [\#89](https://github.com/svenkubiak/mangooio/issues/89) Added Internal Server Error to Response class \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Updated documentation \(svenkubiak\)

### Version 2.0.1

Released at 13.12.2015

* Fixed bug in documentation asciidoc file \(svenkubiak\)

### Version 2.0.0

Released at 13.12.2015

* [\#79](https://github.com/svenkubiak/mangooio/issues/79) Add Server-Sent Events handler \(svenkubiak\)
* [\#78](https://github.com/svenkubiak/mangooio/issues/78) Switched to plugin and dependency management in root pom.xml \(svenkubiak\)
* [\#69](https://github.com/svenkubiak/mangooio/issues/69) Restructured integration tests \(svenkubiak\)
* [\#76](https://github.com/svenkubiak/mangooio/issues/76) Improved handling of values in forms \(svenkubiak\)
* [\#77](https://github.com/svenkubiak/mangooio/issues/77) Added option for adding custom cookies \(svenkubiak\)
* [\#75](https://github.com/svenkubiak/mangooio/issues/75) Fixed bug that did not handle remember in authentication correctly \(svenkubiak\)
* [\#74](https://github.com/svenkubiak/mangooio/issues/74) Refactored test utilities \(svenkubiak\)
* [\#64](https://github.com/svenkubiak/mangooio/issues/64) Move to log4j2 for logging \(svenkubiak\)
* [\#53](https://github.com/svenkubiak/mangooio/issues/53) Extracted Mailer to own extension \(svenkubiak\)
* [\#66](https://github.com/svenkubiak/mangooio/issues/66) Removed all redundant legacy code \(svenkubiak\)
* [\#45](https://github.com/svenkubiak/mangooio/issues/45) Removed all @deprecated methods and classes \(svenkubiak\)
* Refactored routing mechanism to routes.yaml file \(svenkubiak\)
* Code cleanup, refactorings and more JavaDoc \(svenkubiak\)
* Updated Documentation \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.3.Final -&gt; 1.3.10.Final
  * guava 18.0 -&gt; 19.0
  * fluent-hc 4.4.1 -&gt; 4.5.1
  * fluentlenium-core 0.10.3 -&gt; 0.10.8
  * json-path 2.0.0 -&gt; 2.1.0