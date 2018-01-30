Getting started with Nano is easy.  
Simply, follow the step-by-step guide below.  

#### Table of Contents
1. [Solution](quick-guide#1-solution)
2. [Application](quick-guide#2-application)
3. [Configuration](quick-guide#3-configuration)
4. [Logging](quick-guide#4-logging)
5. [Data](quick-guide#5-data)
6. [Eventing](quick-guide#6-eventing)
7. [Models](quick-guide#7-models)
8. [Controllers](quick-guide#8-controllers)
9. [Done](quick-guide#9-done)






The solution structure is rather simple, when using Nano.  
Having a separate project for models, criteria and events, can be beneficial when other services needs to interact or exchange messages. It's completely viable to choose a different structure, as Nano isn't dependent on any specific structure.  

### Solution Structure
It's recommended to follow the solution structure as shown below.  
#### Models (shared)
* Criterias
  * ```MyeQueryCriteria.cs```
* Events
  * ```MyCreatedEvent.cs```
* ```MyEntity.cs```

#### Service (entry-point)
* Controllers
  * ```MyController.cs```
* Data
  * Mappings
    * ```MyEntityMapping.cs```
  * Migrations
    * ```Initial.cs```
  * ```MyDbContext.cs```
* Eventing
  * ```MyCreatedHandler.cs```
* Views
* ```appsettings.{environment}.json```
* ```Program.cs```
* ```MyApplication.cs```









### 1. Solution
1.1 &nbsp; Create a solution.  
1.2 &nbsp; Create a new .NET Core 2.0+ web project.  
1.3 &nbsp; Optionally, add docker-compose project (recommended).  
1.4 &nbsp; Add [NanoCore Nuget package](https://www.nuget.org/packages/NanoCore/) to the project.  

### 2. Application
2.1 &nbsp; Open ```Startup.cs```, and replace its contents with following.  

  ```csharp
  using Microsoft.Extensions.Configuration;
  using Nano.App;

  namespace Org.Service
  {
      public class Application : DefaultApplication
      {
          public Application(IConfiguration configuration)
              : base(configuration)
          { }
      }
  }
  ```
2.2 &nbsp; Next, open ```program.cs``` and replace it's contents with the following.  

  ```csharp 
  using Microsoft.AspNetCore.Hosting;
  using Nano.App;

  namespace Org.Service
  {
      public class Program
      {
          public static void Main()
          {
              DefaultApplication
                  .ConfigureApp<Application>()
                  .ConfigureServices(x =>
                  {
                  })
                  .Build()
                  .Run();
          }
      }
  }
  ```  
### 3. Configuration
3.1 &nbsp; Last, open ```appsettings.json``` and replace it's contents with the following.  
Alter the values accordingly, see [Configuration](Configuration) for details about the variables and their impact. Also, don't forget to alter any environment override files.  

See default ```appsettings.json``` [**here**](App-Settings).  

### 4. Logging
4.1 &nbsp; Modify, the ```Main()``` method in ```program.cs```, by adding a dependency registration for the ```ILoggingProvider```. In this case the Serilog provider is used.

  ```csharp
  DefaultApplication
      .ConfigureApp<Application>()
      .ConfigureServices(x =>
      {
          x.AddLogging<SerilogProvider>();
      })
      .Build()
      .Run();
  ```

### 5. Data
5.1 &nbsp; Add a new class, and derive from ```DefaultDbContext```, which implements ```DbContext``` from Entity Framework, as shown below.   
  
  ```csharp
  using System;
  using Microsoft.EntityFrameworkCore;
  using Nano.Data.Models.Mappings.Extensions;
  using Nano.Services.Data;
  
  namespace Org.Service.Data
  {
      public class MyDbContext : DefaultDbContext
      {
          public MyDbContext(DbContextOptions options)
              : base(options)
          {  }

          protected override void OnModelCreating(ModelBuilder modelBuilder)
          {
              base.OnModelCreating(modelBuilder);
          }
      }
  }
  ```
5.2 &nbsp; Modify, the ```Main()``` method in ```program.cs```, by adding a dependency registration for the ```IDataProvider``` and ```MyDbContext```. In this case the MySQL provider is used alongside the data context.

  ```csharp
  DefaultApplication
      .ConfigureApp<Application>()
      .ConfigureServices(x =>
      {
          x.AddLogging<SerilogProvider>();
          x.AddDataContext<MySqlProvider, MyDbContext>();
      })
      .Build()
      .Run();
  ```
### 6. Eventing
6.1 &nbsp; Modify, the ```Main()``` method in ```program.cs```, by adding a dependency registration for the ```IEventingProvider```. In this case ```EasyNetQProvider``` is used.  

  ```csharp
  DefaultApplication
      .ConfigureApp<Application>()
      .ConfigureServices(x =>
      {
          x.AddLogging<SerilogProvider>();
          x.AddDataContext<MySqlProvider, MyDbContext>();
          x.AddEventing<EasyNetQProvider>();
      })
      .Build()
      .Run();
  ```
6.2 &nbsp; Create a class for the exchange.  

  ```csharp 
  namespace Org.Service.Models.Events
  {
      public class MyEvent
      {
          public virtual string PropertyOne { get; set; }
      }
  }
  ```

6.3 &nbsp; Publishing the event can be done from anywhere within the controller actions. The ```IEventing``` interface is injected into controller constructors.   

  ```csharp
  this.Eventing.Publish(@event);
  ```
6.4 &nbsp; Subscribing to the event is done by creating a class implementing the ```IEventHandler``` interface, as shown below.  

  ```csharp
  using System;
  using Nano.Eventing.Interfaces;
  using Nano.Services.Interfaces;
  using Org.Service.Models.Events;
  using Serilog;

  namespace Org.Service.Eventing.Handlers
  {
      public class MyEventHandler : IEventingHandler<MyEvent>
      {
          protected virtual ILogger Logger { get; }
          protected virtual IService Service { get; }

          public MyEventHandler(ILogger logger, IService service)
          {
              this.Logger = logger;
              this.Service = service;
          }

          public void Callback(MyEvent @event)
          {
              this.Logger.Information("Callback Invoked.");
          }
      }
  }
  ```
### 7. Models
7.1 &nbsp; Create Model.  

  ```csharp 
  using System.ComponentModel.DataAnnotations;
  using Nano.Models;

  namespace Org.Service.Models
  {
      public class MyEntity : DefaultEntity
      {
          [Required]
          [MaxLength(255)]
          public virtual string PropertyOne { get; set; }
      }
  }
```
7.2 &nbsp; Create Model Mapping.  

  ```csharp 
  using System;
  using Microsoft.EntityFrameworkCore.Metadata.Builders;
  using Nano.Data.Models.Mappings;
  using Org.Service.Models;

  namespace Org.Service.Data.Models.Mappings
  {
      public class MyEntityMapping : DefaultEntityMapping<MyEntity>
      {
          public override void Map(EntityTypeBuilder<MyEntity> builder)
          {
              base.Map(builder);

              builder
                  .Property(x => x.PropertyOne)
                  .HasMaxLength(255)
                  .IsRequired();
          }
      }
  }
```
7.3 &nbsp; Add ```MyEntity``` and ```MyEntityMapping``` to the ```OnModelCreating(...)``` method of the ```MyDbContext```, as shown below.  

  ```csharp
  protected override void OnModelCreating(ModelBuilder modelBuilder)
  {
      base.OnModelCreating(modelBuilder);

      modelBuilder
          .AddMapping<MyEntity, MyEntityMapping>()
  }
  ```
7.4 &nbsp; Add more properties, entities and mappings.  

### 8. Controllers
8.1 &nbsp; Create Query Criteria.  

  ```csharp 
  using DynamicExpression;
  using Nano.Models.Criterias;

  namespace Org.Service.Models.Criterias
  {
      public class MyQueryCriteria : DefaultQueryCriteria
      {
          public virtual string PropertyOne { get; set; }

          public override CriteriaExpression GetExpression<TEntity>()
          {
              var filter = base.GetExpression<TEntity>();

              if (this.PropertyOne != null)
                  filter.StartsWith("PropertyOne", this.PropertyOne);

              return filter;
          }
      }
  }
```
8.2 &nbsp; Create Controller.  

  ```csharp 
  using Microsoft.Extensions.Logging;
  using Nano.Eventing.Interfaces;
  using Nano.Services.Interfaces;
  using Nano.Web.Controllers;
  using Org.Service.Models;
  using Org.Service.Models.Criterias;

  namespace Org.Service.Controllers
  {
      public class MyController : DefaultController<MyEntity, MyQueryCriteria>
      {
          public MyController(ILogger logger, IService service, IEventing eventing)
              : base(logger, service, eventing)
          { }
      }
  }
  ```
8.3 &nbsp; Add more criterias, controllers and actions. Optionally, override base class methods for extended functionality or add additional actions as needed.

### 9. Done
9.1 &nbsp; The implementation is complete.  
9.2 &nbsp; See full Nano solution implementation, with docker-compose, [here](https://github.com/Nano-Services/Nano/tree/master/NanoCore.Example)
