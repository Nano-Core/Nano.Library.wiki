Nano is a .NET Core library, by combining and packaging the common practices.  

This project was inspired from the experience of continuously having to write similar mundane implementations over and over, for non-business related features. By applying well-known patterns and conventions, allowing customization through injection and configuration, Nano tries to solve this.  

Nano Offers configurable providers to easily manage things like Logging, Data Context and Message Queuing (Eventing), and to seamlessly derive concrete service, controller and model implementations from rich base class abstractions and default implementations. Nano ensures focus remains on modelling the business models and operations.  

#### Simple Example
Create a new .NET core solution, include the Nano package, and implement as shown below.  
```csharp 
// program.cs Main.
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
public class MyDbContext : DefaultDbContext { } // EF DbContext Implementation. 
public class MyController : DefaultController<MyEntity, MyCriteria> { } // Controller Implementation. 
public class MyApplication : DefaultApplication { } // Application Implementation. 
```