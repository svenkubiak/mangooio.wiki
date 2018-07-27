T
his is an overview of the out-of-thebox configuration options for the application.yaml and their default values, if the properties are not configured in the application.yaml file.

| Option name | Description | Default value |
| :--- | :--- | :--- |
| application.secret | The application secret | Random value |
| application.name | The name of the application | mangooio |
| application.controller | The package name containing the application controllers | controllers |
| application.language | The default language of the application | en |
| application.minify.js | Wether to minify javascript assets or not | false |
| application.minify.css | Wether to minify stylesheet assets or not | false |
| application.preprocess.less | Enable LESS file preprocessing | false |
| application.preprocess.sass | Enable SASS file preprocessing | false |
| application.masterkey | Absolute path to the master key file used for encrypted configuraiont values | – |
| application.threadpool | Number of threads in the ExecutionManager | 10 |
| application.admin.enable | Enable or disable the administrative /@admin URL | false |
| application.admin.username | The username for all administrative URLs | – |
| application.admin.password | The password for all administrative URLs as JBcrypt hashed value | – |
| application.jwt.signkey | The key used to sign the Json Web Token | – |
| application.jwt.encryptionkey | The key used to encrypt the Json Web Token | The application secret |
| application.jwt.encrypt | Whether to encrypt the Json Web Token or not | false |
| application.headers.xssprotection | Header for XSS protection | 1 |
| application.headers.xcontenttypeoptions | Header for X-ContentType options | nosniff |
| application.headers.xframeoptions | Header X-Frame options | DENY |
| application.headers.refererpolicy | Header for Referer Policy | no-referrer |
| application.headers.server | Header for server identity | Undertow |
| application.headers.contentsecuritypolicy | Header for Content Security Policy | - |
| connector.ajp.host | The host of the AJP connector | – |
| connector.ajp.port | The port of the AJP connector | – |
| connector.http.host | The host of the HTTP connector | – |
| connector.http.port | The port of the HTTP connector | – |
| cookie.version | Sets the version of a session cookie | 0 |
| cookie.name | The name of the session cookie | $application.name-MANGOOIO-SESSION |
| cookie.expires | The time in seconds when the session expires | 86400 |
| cookie.encrypt | Whether to encrypt the session cookie or not | false |
| cookie.secure | Whether to set the secure flag for the session cookie or not | false |
| cache.cluster.enable | Whether to enable or disable clustered cache configuration | false |
| cache.cluster.url | The URL of the clustered cache configuration | – |
| auth.cookie.name | The name of the authentication cookie | $application.name-MANGOO-AUTH |
| auth.cookie.expire | The time in seconds how long the user stays logged in even is the browser is closed | 3600 |
| auth.cookie.remember.expire | The time in seconds how long the user stays logged in if remember is set with true when logging in | 1209600 |
| auth.cookie.encrypt | Whether to encrypt the authentication cookie or not | false |
| auth.cookie.version | Sets the version of an authentication cookie | 0 |
| auth.cookie.secure | Whether to set the secure flag for the auth cookie or not | false |
| auth.login.redirect | The URL a user is redirected when not logged in | – |
| auth.lock | Number of failed login attempts after which the user account is locked for 60 minutes | 10 |
| scheduler.autostart | Wether to autostart the scheduler or not | true |
| scheduler.package | The package containing the quartz scheduler jobs | jobs |
| smtp.host | The host of your SMTP server | localhost |
| smtp.port | The port of your SMTP server | 25 |
| smtp.username | The username of your SMTP server | – |
| smtp.password | The password of your SMTP server | – |
| smtp.from | The default SMTP from address | mangoo I/O application noreply@example.com |
| smtp.ssl | Wether or not to use SSL with your SMTP server | false |
| undertow.maxentitysize | The maximum limit of an entity size in byte | 4194304 |