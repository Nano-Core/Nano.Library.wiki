In Nano, an application refers to the part of defining, building and running a host process.  

The implementation isn't much different from the regular approach, when building .Net 2.0 Core applications. The ```WebHost``` is being configured, build and executed. Nano simplifies registering common application dependencies, based on the supplied configuration.  

The following topics covers applications.

#### Table of Contents
* **[Summary](application#summary)**
* **[Config](application#config)**
* **[Start-Up](application#start-up)**
* **[Build and Run](application#build-and-run)**
* **[Injected Services](application#injected-services)**

*** 

### Summary
A few abstractions and interfaces are used to control an application.  
This resembles the ```startup.cs``` class you would normally implement, but includes much more.

The interface ```IApplication``` defines an application. When building the ```WebHost``` of the application, the interface is injected as dependency, resolving to the type implemented in your application.  

The abstract class ```BaseApplication```, implements ```IApplication```. Most importantly, it contains a static method ```ConfigureApp<TApplication>(...)```, responsible for initializing and configuring dependencies required by Nano. The ```appsettings``` configuration file defines the behavior of services registered by Nano.

The ```DefaultApplication``` class derives from ```BaseApplication```. It's the concrete implementation of the application startup class.  

##### Object Model Diagram
![Applications](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Applications.png)

*** 

### Config
The ```appsettings.{environment}.json``` contains the configurational information used by Nano, when initializing and building the application. Read more about the **[[Configuration]]**.  

The ```App``` section of the configuration defines behavior related to hosting, environment and application. The section is serialized into an instance of ```AppOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

The ```App``` section of the configuration file, is shown below. Default values listed.  

##### App Section
```json
"App": {
  "Name": "Application",
  "Description": null,
  "Version": "1.0.0",
  "TermsOfService": null, 
  "Contact": {
    "Name": null,
    "Email": null,
    "Url": null
  },
  "License": {
    "Name": null,
    "Url": null
  },
  "Hosting": {
    "Root": "api",
    "Ports": [
    ]
  },
  "Cultures": {
    "Default": "en-US",
    "Supported": [
      "en-US"
    ]
  }
}
```

##### App Variables
**```Name```**  
The name of the application.  
Used with swagger-gen documentation.  

**```Description```**:  
A description of the application.  
Used with swagger-gen documentation.  

**```Version```**  
The current version of the application.  
Used with swagger-gen documentation.  

**```TermsOfService```**  
The terms of service associated with the application.  
Used with swagger-gen documentation.  

**```Contact```**:  
The contact information of the person or organization.  
Used with swagger-gen documentation.  
* **```Name```**: The contact name.
* **```Email```**: The contact email address.
* **```Url```**: The contact url (if any).

**```License```**:  
The license information associated with the application.  
Used with swagger-gen documentation.  
* **```Name```**: The name of the license.   
* **```Url```**: Reference to the license of the application.  

**```Hosting```**  
The configurable hosting parameters.  
* **```Root```** The root path of application routing. ```http://0.0.0.0/{root}/```.  
* **```Ports```** The ports that the application will be configured to listen and respond to.  

**```Cultures```**  
The cultures supported by the application for requests and user-interface.  
* **```Default```**: The default locale.  
* **```Supported```**: Other supported locales.  

*** 

### Start-Up
The application implementation in nano, is essentially the ```startup.cs``` class of .Net Core.  

The ```DefaultApplication``` implementation is the default startup class, and normally deriving your own implementation isn't needed. In fact, it's recommended not to, and instead configure any custom requirements within the ```.ConfigureServices(...)``` method of the ```WebHostBuilder```, as explained next in **[Build and Run](application#build-and-run)**.  

Should more advanced setup be required, and implementing custom startup class can't be avoided, derive the implementation
from ```DefaultApplication```, and override any methods as needed. Remember to invoke base method implementations!

##### Sample Implementation
```csharp
using Microsoft.Extensions.Configuration;
using Nano.App;

namespace Org
{
    public class MyApplication : DefaultApplication 
    { 
        public MyApplication(IConfiguration configuration)
            : base(configuration)
        {

        }
    }
}
```

*** 

### Build and Run
This covers the entry point of the application, and how the startup implementation is applied.  

The static method of ```BaseApplication``` for configuring the application, must be invoked in the ```Main(...)``` method of ```Program``` class. The method has an overload, and may be invoked with or without a generic type paramter, defining the startup class.
* ```.ConfigureApp()```
* ```.ConfigureApp<TApplication>()```

The method returns a ```WebHostBuilder```, from which additional custom configuration may be appended.

##### Sample Implementation
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;

namespace Org
{
    public class Program
    {
        public static void Main()
        {
            BaseApplication
                .ConfigureApp<MyApplication>()
                .ConfigureServices(x =>
                {
                    // Register Providers...
                })
                .Build()
                .Run();
        }
    }
}
```
The method ```ConfigureApp<TApplication>()``` is responsible for defining hosting, environment, application, services, dependencies and so on. It's not recommended to bypass it!  

A ```WebHostBuilder``` is returned, having dependencies registered and services configured, based on the configuration specified in ```appsettings.json```. The generic type parameter ```TApplication```, defines the ```startup.cs``` type implemented above  (```MyApplication```).  

At this point the application is defined, built and running.

*** 

### Injected Services
The ```ConfigureApp<TApplication>()``` method configures the hosting, environment, services and so on.  

Frist, an instance of ```IConfiguration``` is created, registering the configuration from ```appsettings.{environment}.json```, from environment variables or from command-line arguments (```params string[] args```). The created instance is associated with the ```WebHostBuilder```.  


For a full list of supported services, see 
* [Appendix: Supported Features](supported-features) 
* [Appendix: Injected Dependencies](injected-dependencies) 


Hosting and Environment 
Other hosting, environment and configuration related services are configured as shown below.
* Using kestrel, ```.UseKestrel()```
* Setting content root, ```.UseContentRoot(path)```
* Setting environment, ```.UseEnvironment(environment)```
* Registering configuration instance, ```.UseConfiguration(configuration)```
* Registering url's, ```.UseUrls(urls)```
* Configuring shutdown timeout, ```.UseShutdownTimeout(10)```
* Enabling capture startup errors, ```.CaptureStartupErrors(true)```

Service Dependencies
Many application parts belonging to both Nano and to various third-party service providers, gets injected and configured when the application is being defined and built.  
* Api Client (rpc), ```.AddApi()```.
* Session Management, ```.AddSession()```.
* Version Management, ```.AddVersioning()```.
* Documentation Generation (Swagger), ```.AddDocumentation()```.
* Static Files, ```.UseStaticFiles()```.
* Response Compression (gzip), ```.AddGzipCompression()``` and ```.UseResponseCompression()```.
* Exception Handling, ```.AddHttpExceptionHandlingMiddleware()```.
* Http Forward Headers, ```.UseForwardedHeaders()```.
* Http Cross-Origin Resource Sharing (CORS), ```.AddCors()```.
* Http Context Logging , ```.AddHttpContextLoggingMiddleware()```.
* Http Request Identifier, ```.AddHttpRequestIdentifierMiddleware()```.
* Http Content Type Negotiation, ```.AddHttpContentTypeMiddleware()```.  
  Supported formats: ```json``` - ```html``` - ```xml``` - ```text```.
* Http Request / Response Localization, ```.UseRequestLocalization()```, ```.AddLocalization()```.
* Mvc Route Mapping (default), ```.MapRoute(...)``` - ```/{controller=Home}/{action=Index}/{id?}```.
* Mvc Entity Identity Json Serializer, ```DefaultEntityContractResolver```.
* Mvc Query Criteria Model Binder Provider, ```QueryModelBinderProvider```. Model binding for ```Query<TCriteria>```.
* Additional application parts, services, components and assembly defined dependencies.  

***