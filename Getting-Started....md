Getting started with Nano is easy.  
Simply, follow the step-by-step guide below.  


#### 1. Solution

1.1 &nbsp; Create a new .NET Core 2.0+ web project and solution.  
1.2 &nbsp; Add [NanoCore](https://www.nuget.org/packages/NanoCore/) Nuget package to the project.  

#### 2. Application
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



```csharp 
public class MyEntity : DefaultEntity { } // Entity (Model) Implementation. 
public class MyCriteria : DefaultCriteria { } // Criteria (Query) Implementation. 
public class MyDbContext : DefaultDbContext { } // EF DbContext Implementation. 
public class MyController : DefaultController<MyEntity, MyCriteria> { } // Controller Implementation. 
public class MyApplication : DefaultApplication { } // Application Implementation. 
```