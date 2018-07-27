### Version 4.15.0

Unreleased

* Version bumps \(svenkubiak\)
  * cactoo 0.35 -&gt; 0.36
  * fluentlenium 3.6.0 -&gt; 3.6.1
  * bouncycastle 1.59 &gt; 1.60
  * fast-classpath-scanner 3.1.6 -&gt; 3.1.12
  * http-components 4.5.5 -&gt; 4.5.6
  * undertow-core 2.0.9-Final -&gt; 2.0.11-Final
  * jodd-mail 5.0.2 -&gt; 5.0.3
  * jose4j 0.6.3 -&gt; 0.6.4
  * mockito-core 2.19.0 -&gt; 2.19.1

### Version 4.14.0

Released at 01.07.2018

* [\#357 ](https://github.com/svenkubiak/mangooio/issues/357)Refactored MinificationUtils \(svenkubiak\)
* Sonar refactorings (svenkubiak)
* Version bumps \(svenkubiak\)
  * undertow-core 2.0.7-Final -&gt; 2.0.9-Final
  * prettytime 4.0.1.Final -&gt; 4.0.2.Final
  * scribe-java 5.4.0 -&gt; 5.5.0
  * cactoo-matchers 0.9.1 -&gt; 0.11
  * zxing 3.3.2 -&gt; 3.3.3
  * cactoo 0.33 -&gt; 0.35
  * jackson 2.9.5 -&gt; 2.9.6
  * jodd-mail 4.3.2 -&gt; 5.0.2
  * fast-classpath-scanner 2.20.0 -&gt; 3.1.6
  * mockito-core 2.18.3 -&gt; 2.19.0
  * fluentlenium 3.5.2 -&gt; 3.6.0
  * selenium-java 3.12.0 -&gt; 3.13.0
  * awaitility 3.1.0 -&gt; 3.1.1

### Version 4.13.0

Released at 18.05.2018

* [\#363](https://github.com/svenkubiak/mangooio/issues/363) Keys are now enforced to at least 512 Bit and validated on startup \(svenkubiak\)
* [\#360](https://github.com/svenkubiak/mangooio/issues/360) Switched from commons-email to jodd-email \(svenkubiak\)
* [\#358](https://github.com/svenkubiak/mangooio/issues/358) Refactored and increased cookie handling and security \(svenkubiak\)
* Fixed concurrency bug in dispatcherHandler \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\) 
  * undertow-core 2.0.4.Final -&gt; 2.0.7.Final
  * htmlunit-driver 2.29.0 -&gt; 2.31.0
  * fast-classpath-scanner 2.18.1 -&gt; 2.20.0
  * scribe-java 5.3.0 -&gt; 5.4.0
  * jsass 5.7.0 -&gt; 5.7.3
  * mockito-core 2.18.0 -&gt; 2.18.3
  * cactoo 0.30.0 -&gt; 0.33.0

### Version 4.12.0

Released at 14.04.2018

* [\#353](https://github.com/svenkubiak/mangooio/issues/353) Fixed issue with Admin interface navigation in responsive view \(svenkubiak\)
* [\#352](https://github.com/svenkubiak/mangooio/issues/352) Fixed issue with JWTS Sign key length \(svenkubiak\)
* [\#350](https://github.com/svenkubiak/mangooio/issues/350) Added support for Same Site Cookie Attribute \(svenkubiak\)
* [\#343](https://github.com/svenkubiak/mangooio/issues/350) Added groovy script to auto generate keys in archetype generation \(svenkubiak\)
* Improved sanity checks \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\) 
  * undertow-core 2.0.1.Final -&gt; 2.0.4.Final
  * ehcache-clustered 3.5.0 -&gt; 3.5.2
  * log4j 2.10.0 -&gt; 2.11.0
  * jackson-databind 2.9.4 -&gt; 2.9.5
  * mockito-core 2.16.0 -&gt; 2.18.0
  * jsass 5.5.6 -&gt; 5.7.0
  * freemarker 2.3.27-incubation -&gt; 2.3.28

### Version 4.11.0

Released at 15.03.2018

* Sonar refactorings \(svenkubiak\) 
* Version bumps \(svenkubiak\) 
  * undertow 1.4.22.Final -&gt; 2.0.1.Final
  * fast-classpath-scanner 2.12.0 -&gt; 2.18.0
  * selenium-java 3.8.1 -&gt; 3.11.0
  * htmlunit-driver 2.29.0 -&gt; 2.29.3
  * jsass 5.5.5 -&gt; 5.5.6
  * fluentlenium 3.4.1 -&gt; 3.5.3
  * greenmail 1.5.6 -&gt; 1.5.7
  * mockito-core 2.13.0 -&gt; 2.16.0
  * governator 1.17.4 -&gt; 1.17.5
  * ehcache-clustered 3.4.0 -&gt; 3.5.0
  * guice 4.1.0 -&gt; 4.2.0
  * awaitility 3.0.0 -&gt; 3.1.0
  * scribe-java 5.2.0-java7again -&gt; 5.3.0
  * maven-core 3.5.2 -&gt; 3.5.3

### Version 4.10.0

Released at 31.01.2018

* [\#344](https://github.com/svenkubiak/mangooio/issues/344) Added multikey encryption/decryption for config values \(svenkubiak\)
* [\#342](https://github.com/svenkubiak/mangooio/issues/342) Session and Authentication cookie now use separate sign and encryption keys \(svenkubiak\)
* Updated AdminLTE and additional CSS/JS to latest version \(svenkubiak\) 
* Added RandomString method to CryptoUtils \(svenkubiak\)
* Added additional validators \(svenkubiak\)
* Sanity checks are now also display in @admin interface \(svenkubiak\)
* Sonar refactorings \(svenkubiak\) 
* Version bumps \(svenkubiak\) 
  * undertow-core 1.4.21.Final -&gt; 1.4.22.Final
  * httpmime 4.5.4 -&gt; 4.5.5 
  * bcprov-jdk15on 1.58 -&gt; 1.59
  * fast-classpath-scanner 2.9.3 -&gt; 2.12.0
  * htmlunit-driver 2.28.4 -&gt; 2.29.0
  * jackson-databind 2.9.3 -&gt; 2.9.4
  * scribe-java 5.0.0 -&gt; 5.2.0
  * jsass 5.5.4 -&gt; 5.5.5
  * zxing 3.3.1 -&gt; 3.3.2

### Version 4.9.0

Released at 21.12.2017

* Added option to enable metrics independently of @admin interface \(svenkubiak\)
* Metrics now count all requests \(svenkubiak\) 
* Sonar refactorings \(svenkubiak\) 
* Version bumps \(svenkubiak\) 
  * htmlunit-driver 2.28 -&gt; 2.28.4
  * jsass 5.5.3 -&gt; 5.5.4
  * scribe-java 4.2.0 -&gt; 5.0.0 
  * log4j 2.9.1 -&gt; 2.10.0    
  * greenmail 1.5.5 -&gt; 1.5.6
  * httpmime 4.5.3 -&gt; 4.5.4 
  * selenium-java 3.7.1 -&gt; 3.8.1 
  * mockito-core 2.12.0 -&gt; 2.13.0
  * jackson-databind 2.9.2 -&gt; 2.9.3

### Version 4.8.0

Release at 17.11.2017

* [\#332](https://github.com/svenkubiak/mangooio/issues/332) Added option to reset Metrics \(svenkubiak\)
* [\#328](https://github.com/svenkubiak/mangooio/issues/328) Added REST/JSON call to @admin pages \(svenkubiak\)
* [\#327](https://github.com/svenkubiak/mangooio/issues/327) Added sanity checks to application startup \(svenkubiak\)
* Repleaced LESS4j with new LESS compiler due to outdated dependencies \(with CVEs\) in LESS4j \(svenkubiak\) 
* Sonar refactorings \(svenkubiak\) 
* Version bumps \(svenkubiak\) 
  * commons-lang3 3.6 -&gt; 3.7
  * undertow-core 1.4.20.Final -&gt; 1.4.21.Final
  * fast-classpath-scanner 2.8.0 -&gt; 2.9.3
  * freemarker 2.3.26-incubating -&gt; 2.3.27-incubating
  * selenium-java 3.6.0 -&gt; 3.7.1
  * mockito-core 2.11.0 -&gt; 2.12.0
  * htmlunit-driver 2.27 -&gt; 2.28 

### Version 4.7.2

Released at 05.11.2017

* Fixed bug that did not load env specific Log4J2 configuration \(svenkubiak\)

### Version 4.7.1

Released at 01.11.2017

* [\#329](https://github.com/svenkubiak/mangooio/issues/329) Fixed bug with custom appenders and Log4J2 configuration \(svenkubiak\)

### Version 4.7.0

Released at 25.10.2017

* Added additional Unit tests \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\) 
  * jackson-databind 2.9.0.pr4 -&gt; 2.9.2
  * mockito-core 2.9.0 -&gt; 2.11.0
  * log4j 2.9.0 -&gt; 2.9.1
  * fast-classpath-scanner 2.4.7 -&gt; 2.8.0
  * jjwt 0.7.0 -&gt; 0.8.0
  * fluentlenium 3.3.0 -&gt; 3.4.1
  * junit-toolbox 2.3 -&gt; 2.4
  * dsiutils 2.4.0 -&gt; 2.4.2
  * commons-io 2.5 -&gt; 2.6
  * maven-core 3.5.0 -&gt; 3.5.2
  * zxing 3.3.0 -&gt; 3.3.1

### Version 4.6.0

Released at 05.09.2017

* [\#314](https://github.com/svenkubiak/mangooio/issues/313) Added examples project \(svenkubiak\)
* [\#313](https://github.com/svenkubiak/mangooio/issues/313) Enhanced rate limit handling \(svenkubiak\)
* [\#312](https://github.com/svenkubiak/mangooio/issues/312) Refactored TOTP support \(svenkubiak\)
* [\#304](https://github.com/svenkubiak/mangooio/issues/304) Cleanup of dependencies \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\) 
  * undertow 1.4.18.Final -&gt; 1.4.20.Final 
  * ehcache-clsutered 3.3.1 -&gt; 3.4.0
  * scribe-java 4.1.2 -&gt; 4.2.0 
  * jsass 5.5.2 -&gt; 5.5.3
  * fluentlenium 3.2.0 -&gt; 3.3.0
  * fast-classpath-scanner 2.4.2 -&gt; 2.4.7 
  * commons-email 1.4 -&gt; 1.5 
  * zt-exec 1.9 -&gt; 1.10
  * bcprov-jdk15on 1.57 -&gt; 1.58
  * freemarker-java8 1.1.5 -&gt; 1.2.0
  * log4j 2.8.2 -&gt; 2.9.0

### Version 4.5.0

Released at 10.07.2017

* [\#309](https://github.com/svenkubiak/mangooio/issues/302) Added EventBus \(svenkubiak\)
* [\#308](https://github.com/svenkubiak/mangooio/issues/308) Upgraded AdminLTE for Admin pages \(svenkubiak\)
* [\#302](https://github.com/svenkubiak/mangooio/issues/302) Added Governator for Google Guice enhancements \(svenkubiak\)
* Removed unused CSS and JS files in archetype \(svenkubiak\) 
* Refactored internal enums \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow 1.4.13.Final -&gt; 1.4.18.Final
  * jsass 5.5.0 -&gt; 5.5.2
  * fast-classpath-scanner 2.0.19 -&gt; 2.4.2
  * greenmail 1.5.4 -&gt; 1.5.5
  * bcprov-jdk15on 1.56 -&gt; 1.57
  * scribe-java 4.1.0 -&gt; 4.1.2
  * mockito-core 2.7.22 -&gt; 2.8.47 
  * guava 21.0 -&gt; 22.0 
  * json-path 2.2.0 -&gt; 2.4.0   
  * dsiutils 2.3.6 -&gt; 2.4.0   
  * scribe-java 4.1.1 -&gt; 4.1.2 
  * governator 1.17.2 -&gt; 1.17.4    
  * htmlunit-driver 2.26 -&gt; 2.27   

### Version 4.4.1

Released at 19.05.2017

* Fixed bug in archetype generation \(svenkubiak\)

### Version 4.4.0

Released at 02.05.2017

* [\#300](https://github.com/svenkubiak/mangooio/issues/300) Neccassary refactorings of Utility classes to avoid concurrency issues \(svenkubiak\)
* [\#297](https://github.com/svenkubiak/mangooio/issues/297) Enhanced Admin Routes page \(svenkubiak\)
* [\#296](https://github.com/svenkubiak/mangooio/issues/296) Added option to pass parameter as Optional \(svenkubiak\)
* [\#295](https://github.com/svenkubiak/mangooio/issues/295) Added PATCH method \(svenkubiak\)
* [\#291](https://github.com/svenkubiak/mangooio/issues/291) Added option to pass config values as JVM argument \(svenkubiak\)
* Added new admin page for on-the-fly logger configuration \(svenkubiak\)
* Added option to pass masterkey as JVM argument \(svenkubiak\)
* Set default charset for sending emails to UTF-8 \(svenkubiak\)
* Removed JVM properties from admin dashboard and replaced it with memory information \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow 1.4.11.Final -&gt; 1.4.13.Final
  * ehcache-clustered 3.3.0 -&gt; 3.3.1
  * scribejava-apis 4.0.0 -&gt; 4.1.0
  * scribejava-core 4.0.0 -&gt; 4.1.0    
  * mockito-core 2.7.20 -&gt; 2.7.22
  * htmlunit-driver 2.25 -&gt; 2.26
  * junit-toolbox 2.2 -&gt; 2.3
  * maven-core 3.3.9 -&gt; 3.5.0
  * fluentlenium-assertj 3.1.1 -&gt; 3.2.0
  * fluentlenium-junit 3.1.1 -&gt; 3.2.0  
  * log4j 2.8.1 -&gt; 2.8.2
  * jackson-databind 2.8.7 -&gt; 2.8.8 
  * fast-classpath-scanner 2.0.18 -&gt; 2.0.19
  * greenmail 1.5.3 -&gt; 1.5.4

### Version 4.3.3

Released at 21.04.2017

* Fixed concurrency issue in JSON serializer \(svenkubiak, gowthaman-basuvaraj\)

### Version 4.3.2

Released at 10.04.2017

* Fixed bug that resulted in not decrypting all encrypted config values in some cases \(svenkubiak\)

### Version 4.3.1

Released at 07.04.2017

* [\#284](https://github.com/svenkubiak/mangooio/issues/284) Fixed NPE in CookieParser \(svenkubiak\)
* [\#282](https://github.com/svenkubiak/mangooio/issues/282) Fixed failing decryption of encrypted config values \(svenkubiak\)

### Version 4.3.0

Released at 31.03.2017

* [\#276](https://github.com/svenkubiak/mangooio/issues/276) Added OPTIONS HTTP method \(svenkubiak\)
* [\#272](https://github.com/svenkubiak/mangooio/issues/271) Added TwoFactorAuthentication flow into Authentication class \(svenkubiak\)
* [\#271](https://github.com/svenkubiak/mangooio/issues/271) Added JVM options for setting HTTP/AJP host and port \(svenkubiak\)
* [\#269](https://github.com/svenkubiak/mangooio/issues/271) Added option for reverse routing in templates \(svenkubiak\)
* Fixed bug that generated incorrect QR-Code for TwoFactorAuthentication \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * mockito-core 2.7.13 -&gt; 2.7.20
  * fast-classpath-scanner 2.0.17 -&gt; 2.0.18
  * freemarker 2.3.25-incubating -&gt; 2.3.26-incubating
  * jsass 5.4.3 -&gt; 5.5.0

### Version 4.2.1

Released at 13.03.2017

* [\#264](https://github.com/svenkubiak/mangooio/issues/264) Fixed bug when controllers where located in sub-package \(svenkubiak\) 
* [\#267](https://github.com/svenkubiak/mangooio/issues/267) Fixed/Refactored not working location attribute \(svenkubiak\) 

### Version 4.2.0

Released at 03.03.2017

* [\#259](https://github.com/svenkubiak/mangooio/issues/259) Added additional methods for 2FA in Authentication class \(svenkubiak\) 
* [\#256](https://github.com/svenkubiak/mangooio/issues/256) Added handling of multivalue form fields \(svenkubiak\)
* [\#255](https://github.com/svenkubiak/mangooio/issues/255) Fixed wrong spelling in validation messages \(wildunne\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.4.10.Final -&gt; 1.4.11.Final 
  * log4j 2.8 -&gt; 2.8.1
  * mockito-core 2.7.3 -&gt; 2.7.13
  * ehcache-clustered 3.2.0 -&gt; 3.3.0  
  * fast-classpath-scanner 2.0.13 -&gt; 2.0.17
  * dsiutils 2.3.3 -&gt; 2.3.6
  * jackson-databind 2.8.6 -&gt; 2.8.7
  * jackson-dataformat-yaml 2.8.6 -&gt; 2.8.7
  * commons-validator 1.5.1 -&gt; 1.6 
  * htmlunit-driver 2.24 -&gt; 2.25

### Version 4.1.1

Released at 27.02.2017

* Fixed NPE when request parameter is missing \(svenkubiak\)

### Version 4.1.0

Released at 06.02.2017

* [\#250](https://github.com/svenkubiak/mangooio/issues/250) Added support for Java 8 in Freemarker \(svenkubiak\)
* [\#249](https://github.com/svenkubiak/mangooio/issues/249) Introduced prettytime in Freemarker template \(svenkubiak\)
* [\#247](https://github.com/svenkubiak/mangooio/issues/247) Checked and verified HTTP security header \(svenkubiak\)
* [\#244](https://github.com/svenkubiak/mangooio/issues/244) Enhanced scheduler \(svenkubiak\)
* [\#241](https://github.com/svenkubiak/mangooio/issues/241) Added location attribute \(svenkubiak\)
* [\#238](https://github.com/svenkubiak/mangooio/issues/2238) Updated version in archetype \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.4.7.Final -&gt; 1.4.10.Final
  * log4j 2.7 -&gt; 2.8
  * jsass 5.4.0 -&gt; 5.4.3
  * mockito-core 2.7.0 -&gt; 2.7.3
  * fast-classpath-scanner 2.0.9 -&gt; 2.0.13
  * websocket-api 9.4.0.v20161208 -&gt; 9.4.1.v20170120
  * websocket-client 9.4.0.v20161208 -&gt; 9.4.1.v20170120
  * jackson-databind 2.8.5 -&gt; 2.8.6
  * jackson-dataformat-yaml 2.8.5 -&gt; 2.8.6
  * scribejava-apis 3.4.1 -&gt; 4.0.0
  * scribejava-core 3.4.1 -&gt; 4.0.0

### Version 4.0.0

Released at 30.12.2016

* [\#236](https://github.com/svenkubiak/mangooio/issues/236) Form enhancement \(svenkubiak\)
* [\#235](https://github.com/svenkubiak/mangooio/issues/235) Cache enhancement \(MarkVink\)
* [\#205](https://github.com/svenkubiak/mangooio/issues/205) Added shutdown of ExecutionService \(svenkubiak\)
* [\#204](https://github.com/svenkubiak/mangooio/issues/204) Added authentication per request \(svenkubiak\)
* [\#203](https://github.com/svenkubiak/mangooio/issues/203) Switch Session, Auth, Flash cookie to Json Web Token \(svenkubiak\)
* [\#191](https://github.com/svenkubiak/mangooio/issues/191) Added limit login attemps \(svenkubiak\)
* [\#191](https://github.com/svenkubiak/mangooio/issues/190) Added request throtteling \(svenkubiak\)
* [\#180](https://github.com/svenkubiak/mangooio/issues/180) Added new enhanced routing \(svenkubiak\)
* [\#179](https://github.com/svenkubiak/mangooio/issues/179) Added additional AJP connector \(svenkubiak\)
* [\#178](https://github.com/svenkubiak/mangooio/issues/178) Added application shutdown method to lifecycle \(svenkubiak\)
* [\#173](https://github.com/svenkubiak/mangooio/issues/173) Admin UI is now using JBCrypt for password hashing \(svenkubiak\)
* [\#175](https://github.com/svenkubiak/mangooio/issues/175) AES256 is now enforced \(svenkubiak\)
* Sonar refactorings \(svenkubiak\)
* Version bumps \(svenkubiak\)
  * undertow-core 1.4.3.Final -&gt; 1.4.7.Final
  * jersey-media-sse 2.23.2 -&gt; 2.25
  * jsass 5.3.0 -&gt; 5.3.1
  * mockito-core 2.2.9 -&gt; 2.7.0
  * ehcache-clustered 3.1.3 -&gt; 3.2.0
  * fast-classpath-scanner 2.0.6 -&gt; 2.0.9
  * websocket-api 9.3.13.v20161014 -&gt; 9.4.0.v20161208
  * websocket-client 9.3.13.v20161014 -&gt; 9.4.0.v20161208
  * bcprov-jdk15on 1.5.5 -&gt; 1.5.6
  * jackson-databind 2.8.4 -&gt; 2.8.5
  * jackson-dataformat-yaml 2.8.4 -&gt; 2.8.5
  * fluentlenium-assertj 3.0.3 -&gt; 3.1.0
  * fluentlenium-junit 3.0.3 -&gt; 3.1.0
  * scribejava-apis 3.2.0 -&gt; 3.4.1
  * scribejava-core 3.2.0 -&gt; 3.4.1