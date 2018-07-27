### Version 3.12.0

Released at 21.04.2017

* Fixed concurrency issue in JSON serializer
* Version bumps \(svenkubiak\)

### Version 3.11.0

Released at 06.02.2017

* Version bumps \(svenkubiak\)

### Version 3.10.0

Released at 15.12.2016

* Version bumps \(svenkubiak\)
  * undertow-core 1.4.7.Final -&gt; 1.4.8.Final
  * guava 20.0 -&gt; 21.0
  * greenmail 1.5.2 -&gt; 1.5.3
  * jackson-databind 2.8.5 -&gt; 2.8.6
  * jackson-dataformat-yaml 2.8.5 -&gt; 2.8.6
  * fleunt-hc 4.5.2 -&gt; 4.5.3
  * jsass 5.4.0 -&gt; 5.4.3
  * fast-classpath-scanner 2.0.9 -&gt; 2.0.13
  * websocket-client 9.3.12.v20160915 -&gt; 9.4.1.v20170120
  * hazelcast-client 3.7.2 -&gt; 3.7.5
  * log4j-api 2.7 -&gt; 2.8
  * log4j-core 2.7 -&gt; 2.8
  * log4j-slf4j-impl 2.7 -&gt; 2.8
  * mockito-core 2.3.4 -&gt; 2.7.0
  * bcprov-jdk15on 1.55 -&gt; 1.56

### Version 3.9.0

Released at 26.10.2016

* [\#230](https://github.com/svenkubiak/mangooio/issues/230) Added option to pass JVM args \(gowthaman-basuvaraj\)
* [\#222](https://github.com/svenkubiak/mangooio/issues/222) Added debugger mode to mvn:mangooio run \(gowthaman-basuvaraj\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * pebble 2.2.2 -&gt; 2.2.3
  * htmlunit-driver 2.21-&gt; 2.23
  * jackson-databind 2.8.3 -&gt; 2.8.4
  * jackson-dataformat-yaml 2.8.3 -&gt; 2.8.4
  * hazelcast-client 3.7.1 -&gt; 3.7.2
  * fast-classpath-scanner 2.0.3 -&gt; 2.0.5
  * commons-lang3 3.4 -&gt; 3.5
  * websocket-client 9.3.12.v20160915 -&gt; 9.3.13.v20161014
  * log4j-api 2.6.2 -&gt; 2.7
  * log4j-core 2.6.2 -&gt; 2.7
  * log4j-slf4j-impl 2.6.2 -&gt; 2.7
  * mockito-core 2.1.0-RC.2 -&gt; 2.2.9
  * htmlunit-driver 2.23 -&gt; 2.23.2

### Version 3.8.1

Released at 19.10.2016

* [\#227](https://github.com/svenkubiak/mangooio/issues/227) Response.andContentType now sets the header accordingly \(svenkubiak\)
* Crypto key now only accepts ASCII characters \(svenkubiak\)

### Version 3.8.0

Released at 30.09.2016

* [\#215](https://github.com/svenkubiak/mangooio/issues/215) Fixed StaticLogger warning on startup \(svenkubiak\)
* [\#216](https://github.com/svenkubiak/mangooio/issues/216) Make headers configurable \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.4.0-Final -&gt; 1.4.3.Final
  * hazelcast-client 3.7 -&gt; 3.7.1
  * jackson-databind 2.8.2 -&gt; 2.8.3
  * jackson-dataformat-yaml 2.8.2 -&gt; 2.8.3
  * mockito-core 2.0.111-beta -&gt; 2.1.0-RC.2
  * jetty-websocket 8.1.19.v20160209 -&gt; 8.2.0.v20160908
  * websocket-client 9.3.11.v20160721 -&gt; 9.3.12.v20160915
  * jsass 5.2.0 -&gt; 5.3.0
  * greenmail 1.5.1 -&gt; 1.5.2
  * scribejava-apis 3.1.0 -&gt; 3.2.0
  * scribejava-core 3.1.0 -&gt; 3.2.0
  * fast-classpath-scanner 2.0.1 -&gt; 2.0.3
  * jjwt 0.6.0 -&gt; 0.7.0

### Version 3.7.1

Released at 05.09.2016

* Fixed missing log4j2.yaml file in archetype \(svenkubiak\)
* Fixed missing dependency when using fluentlenium \(svenkubiak\)

### Version 3.7.0

Released at 31.08.2016

* [\#210](https://github.com/svenkubiak/mangooio/issues/210) Added new Admin UI tools page \(svenkubiak\)
* Fixed potential bug in i18n handling \(svenkubiak\)
* Switched from Reflections API to FastClasspathScanner \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * hazelcast-client 3.6.4 -&gt; 3.7
  * jawr-core 3.8 -&gt; 3.9
  * scribejava-apis 3.0.0 -&gt; 3.1.0
  * scribejava-core 3.0.0 -&gt; 3.1.0
  * bcprov-jdk15on 1.54 -&gt; 1.55
  * fluentlenium-core 0.13.2 -&gt; 0.13.3
  * htmlunit-driver 2.21 -&gt; 2.23
  * mockito-core 2.0.106-beta -&gt; 2.0.111-beta
  * jackson-databind 2.8.1 -&gt; 2.8.2
  * jackson-dataformat-yaml 2.8.1 -&gt; 2.8.2

### Version 3.6.0

Released at 18.08.2016

* [\#201](https://github.com/svenkubiak/mangooio/issues/201) Added support for Json Web Token \(svenkubiak\)
* Updated documentation \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.23.Final -&gt; 1.4.0.Final
  * jersey-media-sse 2.23.1 -&gt; 2.23.2
  * mockito-beta 2.0.89-beta -&gt; 2.0.106-beta

### Version 3.5.0

Released at 25.07.2016

* Fixed bug in maven archetype \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * scribejava-apis 2.8.1 -&gt; 3.0.0
  * scribejava-core 2.8.1 -&gt; 3.0.0
  * log4j-1.2-api 2.6.1 -&gt; 2.6.2
  * log4j-api 2.6.1 -&gt; 2.6.2
  * log4j-core 2.6.1 -&gt; 2.6.2
  * greenmail 1.5.0 -&gt; 1.5.1
  * boon-json 0.6.4 -&gt; 0.6.6
  * mockito-beta 2.0.81-beta -&gt; 2.0.89-beta
  * jackson-databind 2.8.0 -&gt; 2.8.1
  * jackson-dataformat-yaml 2.8.0 -&gt; 2.8.1

### Version 3.4.0

Released at 07.07.2016

* [\#194](https://github.com/svenkubiak/mangooio/issues/194) Changed scheduler UI page if no jobs are scheduled \(svenkubiak\)
* [\#193](https://github.com/svenkubiak/mangooio/issues/193) Fixed footer in admin UI \(svenkubiak\)
* [\#184](https://github.com/svenkubiak/mangooio/issues/184) Added confirmation dialogs to scheduler admin UI page \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)

  * scribejava-apis 2.7.3 -&gt; 2.8.1
  * scribejava-core 2.7.3 -&gt; 2.8.1
  * guice 4.0 -&gt; 4.1.0
  * hazelcast-client 3.6.3 -&gt; 3.6.4
  * pebble 2.2.1 -&gt; 2.2.2
  * boon-json 0.6.2 -&gt; 0.6.4

  * freemarker 2.3.24-incubating -&gt; 2.3.25-incubating

  * fluentlenium-core 0.13.0 -&gt; 0.13.1

  * mockito-core 2.0.59-beta -&gt; 2.0.81-beta

  * jackson-databind 2.7.5 -&gt; 2.8.0

  * jackson-dataformat-yaml 2.7.5 -&gt;2.8.0

### Version 3.3.0

Released at 17.06.2016

* [\#183](https://github.com/svenkubiak/mangooio/issues/183) Fixed bug in WebRequest HTTP utility \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * log4j 2.6 -&gt; 2.6.1
  * jersey-media-sse 2.23 -&gt;2.23.1
  * scribejava-apis 2.6.0 -&gt; 2.7.3
  * scribejava-core 2.6.0 -&gt; 2.7.3
  * mockito-core 2.0.54-beta -&gt; 2.0.59-beta
  * jackson-databind 2.7.4 -&gt; 2.7.5
  * jackson-dataformat-yaml 2.7.4 -&gt;2.7.5
  * jsass 5.1.1 -&gt; 5.2.0

### Version 3.2.0

Released at 06.06.2016

* Fixed bug in Crypto class that could cause concurrency issues \(svenkubiak\)
* Fixed bug in TwoFactorUtils that could return wrong numbers \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.22.Final -&gt; 1.3.23.Final
  * boon-json 0.6.1 -&gt; 0.6.2

### Version 3.1.1

Released at 06.06.2016

* Fixed bug in metrics – Listener now only tracks non Admin UI calls \(svenkubiak\)

### Version 3.1.0

Released at 02.06.2016

* [\#168](https://github.com/svenkubiak/mangooio/issues/168) Added first step of enhanced metrics
* [\#167](https://github.com/svenkubiak/mangooio/issues/167) Added option to start/stop scheduler jobs in admin UI
* [\#169](https://github.com/svenkubiak/mangooio/issues/169) Re-added mailer with enhancements
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * jersey-media-sse 2.22.2 -&gt; 2.23
  * hazelcast-client 3.6.2 -&gt; 3.6.3
  * htmlunit-driver 2.2.0 -&gt; 2.2.1
  * scribejava-core 2.5.2 -&gt; 2.6.0
  * scribejava-apis 2.5.2 -&gt; 2.6.0
  * log4j-api 2.5 -&gt; 2.6
  * log4j-core 2.5 -&gt; 2.6
  * mockito-core 2.0.53-beta -&gt; 2.0.54-beta

### Version 3.0.0

Released at 18.05.2016

* [\#104](https://github.com/svenkubiak/mangooio/issues/104) Completely refactored Admin UI \(svenkubiak\)
* [\#165](https://github.com/svenkubiak/mangooio/issues/165) Made test utilities part of the core \(svenkubiak\)
* [\#147](https://github.com/svenkubiak/mangooio/issues/147) Big documentation update \(svenkubiak\)
* [\#85](https://github.com/svenkubiak/mangooio/issues/85) Removed Gzip minification \(svenkubiak\)
* [\#82](https://github.com/svenkubiak/mangooio/issues/82) Added new SASS and LESS compiler \(svenkubiak\)
* [\#164](https://github.com/svenkubiak/mangooio/issues/164) Switched to log4j2 yaml based configuration \(svenkubiak\)
* [\#165](https://github.com/svenkubiak/mangooio/issues/165) Renamed mangooio-test-utilities to mangooio-test \(svenkubiak\)
* [\#112](https://github.com/svenkubiak/mangooio/issues/112) Removed all @deprecated functions and classes \(svenkubiak\)
* [\#111](https://github.com/svenkubiak/mangooio/issues/111) Moved Authentication class to bindings package \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.3.21.Final -&gt; 1.3.22.Final
  * scribejava-apis 2.5.2 -&gt; 2.5.3
  * scribejava-core 2.5.2 -&gt; 2.5.3
  * mockito 2.0.46-Beta -&gt; 2.0.53-Beta
  * quartz 2.2.2 -&gt; 2.2.3
  * boon-json 0.5.7 -&gt; 0.6.1
  * commons-io 2.4 -&gt; 2.5
  * commons-validator 1.5.0 -&gt; 1.5.1
  * jackson-dataformat-yaml 2. 7.3 -&gt; 2.7.4
  * jackson-databind 2.7.3 -&gt; 2.7.4