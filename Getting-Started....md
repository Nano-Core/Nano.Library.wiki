Getting started with Nano is easy.  
Simply, follow the step-by-step guide below.  

**1. Solution**  
1.1 &nbsp; Create a solution.  
1.2 &nbsp; Create a new .NET Core 2.0+ web project.  
1.3 &nbsp; Optionally, add docker-compose project (recommended).  
1.4 &nbsp; Add [NanoCore](https://www.nuget.org/packages/NanoCore/) Nuget package to the project.  

**2. Application**  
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
2.3 &nbsp; Last, open ```appsettings.json``` and replace it's contents with the following.  
Alter the values accordingly, see [Configuration Wiki](Configuration) for details about the variables and their impact. Also, don't forget to alter any environment override files.  
```json
{
  "App": {
    "Name": "MyApp",
    "Version": "1.0.0",
    "Description": null,
    "TermsUrl": null,
    "LicenseUrl": null,
    "Cultures": {
      "Default": "en-US",
      "Supported": [
        "da-DK",
        "en-US"
      ]
    },
    "Hosting": {
      "Path": "api",
      "Ports": [ 80, 5000 ]
    },
    "Switches": {
      "EnableSession": true,
      "EnableDocumentation": true,
      "EnableGzipCompression": true,
      "EnableHttpContextExtension": true,
      "EnableHttpRequestIdentifier": true,
      "EnableHttpRequestLocalization": true
    }
  },
  "Data": {
    "BatchSize": "25",
    "UseMemoryCache": true,
    "ConnectionString": "Server=mysql;Database=examplesDb;Uid=myUser;Pwd=myPassword"
  },
  "Logging": {
    "LogLevel": "Debug",
    "Sinks": [
      "Console"
    ],
    "LogLevelOverrides": [
      {
        "Namespace": "System",
        "LogLevel": "Warning"
      }
    ]
  },
  "Eventing": {
    "Host": "rabbitmq",
    "VHost": "/",
    "Port": 5672,
    "AuthenticationCredential": {
      "Username": "myUser",
      "Password": "myPassword"
    },
    "UseSsl": false,
    "Timeout": 30,
    "Heartbeat": 10
  }
}
```
**3. Data**  
3.1 Add a new class, and derive from ```DefaultDbContext```, which implements ```DbContext``` from Entity Framework, as shown below.   
  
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
              if (modelBuilder == null)
                  throw new ArgumentNullException(nameof(modelBuilder));

              base.OnModelCreating(modelBuilder);
         }
      }
  }
  ```
3.2 &nbsp; Modify, the ```Main()``` method in ```program.cs```, by adding a dependency registration for the ```IDataProvider``` and ```MyDbContext```. In this case the MySQL provider is used alongside the data context.

  ```csharp
  DefaultApplication
      .ConfigureApp<Application>()
      .ConfigureServices(x =>
      {
          x.AddDataContext<MySqlDataProvider, MyDbContext>();
      })
      .Build()
      .Run();
```
**4. Eventing**  
4.1 &nbsp; Modify, the ```Main()``` method in ```program.cs```, by adding a dependency registration for the ```IEventingProvider```. In this case ```EasyNetQ provider is used.

  ```csharp
  DefaultApplication
      .ConfigureApp<Application>()
      .ConfigureServices(x =>
      {
          x.AddEventing<EasyNetQProvider>();
      })
      .Build()
      .Run();
```
4.2 Create a 


4.2 The ```IEventingProvider``` is injected into controllers, and publishing an event can be done as follows.  
  ```csharp
  this.Eventing.Publish(@event);
         

  DefaultApplication
      .ConfigureApp<Application>()
      .ConfigureServices(x =>
      {
          x.AddEventing<EasyNetQProvider>();
      })
      .Build()
      .Run();
```



Add a new class, and derive from ```DefaultDbContext```, which implements ```DbContext``` from Entity Framework, as shown below.  

**5. Models**  
5.1 Create Model.  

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
5.2 Create Model Mapping.  

  ```csharp 
  using System;
  using Microsoft.EntityFrameworkCore.Metadata.Builders;
  using Nano.Data.Models.Mappings;
  using NanoCore.Example.Models;

  namespace Org.Service.Data.Models.Mappings
  {
      public class MyEntityMapping : DefaultEntityMapping<MyEntity>
      {
          public override void Map(EntityTypeBuilder<ExampleEntity> builder)
          {
              if (builder == null)
                  throw new ArgumentNullException(nameof(builder));

              base.Map(builder);

              builder
                  .Property(x => x.PropertyOne)
                  .HasMaxLength(255)
                  .IsRequired();
          }
      }
  }
```
**6. Controllers**  
6.1 Create Query Criteria.  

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
6.2 Create Controller.  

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
