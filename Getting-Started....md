Getting started with Nano is easy.  
Simply, follow the step-by-step guide below.  


#### 1. Solution
1.1 &nbsp;&nbsp; Create a new .NET Core 2.0+ web project.  
1.2 &nbsp;&nbsp; Add [NanoCore](https://www.nuget.org/packages/NanoCore/) Nuget package to the project.  

#### 2. Application
2.1 &nbsp;&nbsp; Open ```Startup.cs```, and replace its contents with following.  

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
2.2 &nbsp;&nbsp; Next, open ```program.cs``` and replace the contents of the static ```Main()``` method, with the following.  

  ```csharp 
  DefaultApplication 
      .GetWebHostBuilder<MyApplication>() 
      .ConfigureServices(x => 
      { 
      }) 
      .Build() 
      .Run(); 
  ```  



```csharp 
public class MyEntity : DefaultEntity { } // Entity (Model) Implementation. 
public class MyCriteria : DefaultCriteria { } // Criteria (Query) Implementation. 
public class MyDbContext : DefaultDbContext { } // EF DbContext Implementation. 
public class MyController : DefaultController<MyEntity, MyCriteria> { } // Controller Implementation. 
public class MyApplication : DefaultApplication { } // Application Implementation. 
```