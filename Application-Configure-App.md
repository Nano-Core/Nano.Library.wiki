The ```ConfigureApp<TApplication>()``` method configures the hosting, environment, services and so on.  

### Configuration
Frist, an instance of ```IConfiguration``` is created, registering the configuration from ```appsettings.{environment}.json```, from environment variables or from command-line arguments (```params string[] args```). The created instance is associated with the ```WebHostBuilder```.  

### Hosting and Environment 
Other hosting, environment and configuration related services are configured as shown below.
* Using kestrel, ```.UseKestrel()```
* Setting content root, ```.UseContentRoot(path)```
* Setting environment, ```.UseEnvironment(environment)```
* Registering configuration instance, ```.UseConfiguration(configuration)```
* Registering url's, ```.UseUrls(urls)```
* Configuring shutdown timeout, ```.UseShutdownTimeout(10)```
* Enabling capture startup errors, ```.CaptureStartupErrors(true)```

### Service Dependencies
Application parts belonging to both Nano and to various third-party service providers, gets injected and configured.  

A full overview of available services and dependencies is available here: [Appendix: Injected Dependencies](injected-dependencies).