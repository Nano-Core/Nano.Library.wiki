Nano uses ```EntityFrameworkCore``` to manage data context, and to map object models to relational database infrastructures.  

### Section
The ```App``` section defines configuration for hosting, environment and application.  

The section of the configuration is loaded into and instance of ```AppOptions```, and added as singleton dependency in the ```IServiceCollection``` during application initialization.  

### App Section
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

### Data Context
First, implement a data context class deriving from ```DefaultDbContext```.  

Since, Nano extend the functionality of ```EntityFrameworkCore```, by deriving a data context implementation from ```DbContext```, it's important derive your data context implementation from ```DefaultDbContext```.  

When implementing models, a mapping must be implemented as well, and associated like this
```builder.AddMapping<MyEntity, MyEntityMapping>()``` in the ```OnModelCreating(builder)```. See [[Models Mappings]] for further details.  

Through the model mapping implementations, models will be mapped to tables, and model properties to columns, in the database.  

```csharp
using System;
using Microsoft.EntityFrameworkCore;
using Nano.Data.Models.Mappings.Extensions;
using Nano.Services.Data;
  
namespace Org.Data
{
    public class MyDbContext : DefaultDbContext
    {
        public MyDbContext(DbContextOptions options)
            : base(options)
        {  }

        protected override void OnModelCreating(ModelBuilder builder)
        {
            base.OnModelCreating(builder);

            builder
                .AddMapping<MyEntity, MyEntityMapping>();
        }
    }
}
```

### Data Provider
Next, choose an implementation of ```IDataProvider```.  

The interface contains a single method ```Configure(...)```, responsible for building the configuration required for the data provider implementation.  

Nano currently supports the following provider types:
* ```MySqlProvider```
* ```InMemoryProvider```
* ```SqlServerProvider```

### Data Configuration
Last, the data context and data provider must be registered as dependencies.  

The sample below, shows how the ```Main()``` of ```program.cs``` should look, when using ```MySqlProvider``` as data provider and ```MyDbContext``` as data context.  

**WARNING**: The order of which provider dependencies gets configured, influences service availability during application initialization. It's recommended to follow the guide-lines described in [Provider Registration Order](Providers#provider-registration-order).  
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;
using Nano.App.Extensions;
using Nano.Data.Providers.MySql;
using Org.Data;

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
                    x.AddDataContext<MySqlProvider, MyDbContext>();
                })
                .Build()
                .Run();
        }
    }
}
```

### Data Dependencies
When configuring the data dependencies, the following interfaces are registered in the ```IServiceCollection```, and may be injected into constructors and other members.
* ```Nano.Data.DataOptions```
* ```Nano.Data.BaseDbContext```
* ```Nano.Data.Interfaces.IDataProvider```
* ```Nano.Services.Interfaces.IService```
* ```Nano.Services.Interfaces.IServiceSpatial```
* ```Nano.Services.Data.DefaultDbContext```

For a full list of supported dependencies, see [Appendix: Injected Dependencies](injected-dependencies).  

### Data Features

#### Create Database
#### Migrate
Standard Entity Framework Core Migration
https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/


#### Caching
Distributed Memory Cache
L2 Cache

#### Import
```DataImportAttribute(Uri)``` 