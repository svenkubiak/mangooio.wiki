# From 2.x.x to 3.0.0

mangoo I/O 3.0.0 is a major release and contains code that will break API compatibility. These are the changes you need to consider when upgrading to version 3.0.0:

* The mangooio-test-utilities artifact has been renamed to mangooio-test
* All @depracted classes and methods have been removed
* The authentication class has been moved from io.mangoo.authentication to io.mangoo.routing.bindings.authentication
* The on-the-fly GZIP compression for CSS and JS files has been removed, as this belongs in a “real” webserver
* The log4j2.xml configuration has been switched to log4j2.yaml configuration, as all configuration files are now YAML based
* The Admin UI was completely refactored and is now available under the /@admin URL. The /@health URL has been removed completely
* The Test-Utitlites for HTTP Requests \(Request, Response and Browser\) have been moved to the core and have been renamed to WebRequest, WebResponse and WebBrowser



