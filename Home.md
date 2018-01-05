Nano is a .NET Core library, by combining and packaging the common practices.  

This project was inspired from the experience of continuously having to write similar mundane implementations over and over, for non-business related features. By applying well-known patterns and conventions, allowing customization through injection and configuration, Nano tries to solve this.

Nano Offers configurable providers to easily manage things like Logging, Data Context and Message Queuing (Eventing), and to seamlessly derive concrete service, controller and model implementations from rich base class abstractions and default implementations. Nano ensures focus remains on modelling the business models and operations.  

### Core
The core functionality of Nano is very simple to use and take advantage of.  

Nano covers the following areas:
* App
* Data
* Eventing
* Logging
* Models
* Services
* Web

Nano provides injectable providers to configure:
* Logging
* Data Context
* Eventing (message queuing)

Nano offers switches to enable or disable application middleware and options:
* Session Management
* Swagger Documentation
* Request / Response Compression (Gzip)
* Http Extensions 
* Http Trace Identifier
* Localization

Nano includes registered services and middleware to handle:
* Exception Handling (Logging)
* Content Type Negotiation (Json, xml, html, text)
* Model State validation
* and more

Nano allows abstractions and default implementations, from which to derive concrete classes
* Models
* Query Criteria
* Services
* Controllers
* Views


#### Really, that easy?:
Yes, in fact a nano-service implementation requires no more than this.  

Creating a new .NET core solution, and including Nano, 

```csharp 
// program.cs 
DefaultApplication 
    .GetWebHostBuilder<MyApplication>() 
    .ConfigureServices(x => 
    { 
        x.AddDataContext<SqlServerProvider, MyDbContext>(); 
        x.AddEventing<EasyNetQProvider>(); 
         
        // Add additional services ... 
    }) 
    .Build() 
    .Run(); 
  
public class MyEntity : DefaultEntity { } // Entity (Model) Implementation. 
public class MyCriteria : DefaultCriteria { } // Criteria (Query) Implementation. 
public class MyDbContext : BaseDbContext { } // EF DbContext Implementation. 
public class MyController : DefaultController<MyEntity, MyCriteria> { } // Controller Implementation. 
public class MyApplication : DefaultApplication { } // Application Implementation. 
``` 
