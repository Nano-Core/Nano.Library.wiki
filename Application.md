The application part, involves defining, building and executing the ```WebHost``` running the application.  

#### Table of Contents
* **[Summary](application#summary)**
* **[Config](application#config)**
* **[Start-Up](application#start-up)**
* **[Build and Run](application#build-and-run)**
* **[Injected Services](application#injected -services)**
* **[Registering Providers](application#registering-providers)**

*** 

### Summary
The interface ```IApplication``` defines an application, registered as singleton dependency when building the ```WebHost```.  

The class ```BaseApplication``` is a base abstract implementation of ```IApplication```. Most importantly, it contains a static method ```ConfigureApp<TApplication>()```, that initializes all providers and dependencies required. The ```appsettings``` configuration file allows for control the registered services and their behavior. More about that later...  

The ```DefaultApplication``` derives directly from ```BaseApplication<IConfiguration>```, using the default Microsoft ```IConfiguration``` as generic parameter type. It has concrete implementations of all members from ```IApplication``` / ```BaseApplication<TApplication>```.  

*** 

### Config
The ```App``` section of the configuration defines the hosting, environment and application aspects. The section is loaded into and instance of ```AppOptions```, and added as singleton dependency in the ```IServiceCollection``` during application startup, and may be injected throughout the application.

The ```App``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed.  
```json
"App": {
  "Name": "Application",
  "Summary": null,
  "Version": "1.0.0",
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
**```Name```**  
The name of the application.  
Used with swagger-gen documentation.  

**```Summary```**:  
A summary description of the application.  
Used with swagger-gen documentation.  

**```Version```**  
The current version of the application.  
Used with swagger-gen documentation.  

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
An application implementation, is essential the same as the ```startup.cs``` implementation.  

It's recommended to derive the implementation from ```DefaultApplication```, and optionally override methods as needed for further dependency injections and setup. It's recommended to use the application implementation shown below, and instead invoke ```ConfigureServices(...)``` on the ```WebHostBuilder``` in ```Program.Main()``` for additional registrations.  

The file location of the startup class, must be in the executing assembly, why nether the ```BaseApplication``` nor ```DefaultApplication``` can be used directly, and inherited implementation is required.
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
That's all.

*** 

### Build and Run
Next, the entry point of the application.  
Replace the contents of the ```program.cs``` file, with the following.
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;

namespace Org
{
    public class Program
    {
        public static void Main()
        {
            DefaultApplication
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

### Registering Providers
To finalize the application entry point implementation, provider dependencies needs to be registered, as shown by comment above. Nano supports three types of providers.
* Data
* Logging
* Eventing

Nano extends the ```IServiceCollection```, with methods for registering each provider type. Notice, that the data provider accepts a second generic parameter - the data context of entity framework core (see [[Data]] for details).  

The snippet below, shows how each different provider type is registered and configured.
```csharp
.ConfigureServices(x =>
{
    x.AddLogging<SerilogProvider>(); // Logging Provider
    x.AddDataContext<MySqlProvider, MyDbContext>(); // Data Provider
    x.AddEventing<EasyNetQProvider>(); // Eventing Provider
})
```
For a full list of supported providers, see [Appendix: Supported Providers](supported-providers).

***