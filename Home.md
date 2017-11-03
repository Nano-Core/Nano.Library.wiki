#### Welcome to Nano.

#### Introduction
Nano is an experiment in building an open-sourced library combining best-practices and patterns for .NET Core micro-services.<br /><br />
This project is inspired from observing and experiencing developers continuously write the same code in different applications, teams, projects or organizations. In most cases applying well-known patterns and conventions can lead to a very noticeable increase in velocity and stability. Through generic structures and injected dependencies, Nano allows the focus to remain on modelling the business requirements, and not worrying about logging, database, hosting, infrastructure and so on.<br /><br />
In fact, a service implementation using Nano doesn’t require more than the example shown below. 
 
 
#### Example Implementation: 
```csharp 
// program.cs 
WebApplication 
    .GetWebHostBuilder<MyApplication>() 
    .ConfigureServices(x => 
    { 
        x.AddLogging<ConsoleProvider>(); 
        x.AddEventing<EasyNetQProvider>(); 
        x.AddDataContext<SqlServerProvider, MyDbContext>(); 
         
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
