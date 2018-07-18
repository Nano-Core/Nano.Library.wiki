### Table of Contents
* [Summary](#summary)
* [Configuration](#configuration)
* [Injected Services](#injected-services)

*** 

### Summary
Coming...

*** 

### Configuration
Coming...

*** 

### Injected Services
When building the ```WebHost```, dependencies related to hosting is configured and initialized. This evolves around defining the hosting process, registering urls, managing environments, and so on.  

Nano configures the following, when building the ```WebHost```.
* Using kestrel, ```.UseKestrel()```
* Setting content root, ```.UseContentRoot(path)```
* Setting environment, ```.UseEnvironment(environment)```
* Registering configuration instance, ```.UseConfiguration(configuration)```
* Registering url's, ```.UseUrls(urls)```
* Configuring shutdown timeout, ```.UseShutdownTimeout(10)```
* Enabling capture startup errors, ```.CaptureStartupErrors(true)```
 
Additionally, Nano initializes and configures common application dependencies, for services like 
* Session
* Logging
* Versioning
* Localization
* Documentation
* Exception Handling
* And More

For a full list of services and dependencies, see [[Injected Dependencies]]

***