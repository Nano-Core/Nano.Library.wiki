Data access management in Nano.  
That includes database creation, transaction management and object-relation-mapping.

#### Table of Contents
* **[Summary](#summary)**
* **[Configuration](#configuration)**
* **[Data Context](#data-context)**
* **[Data Provider](#data-provider)**

*** 

### Summary
Nano uses Entity Framework Core for managing object relation mapping, and handling data contexts within the application.  The main parts of data in Nano, evolves around the data provider and the data context.  

The ```IDataProvider``` is registered during startup, and the implementing type defines the data provider used in the application. The data providers currently supported by Nano, can be referenced in the **[Appendix - Supported Providers](supported-providers)**.  

The ```DbContext``` of Entity Framework is used in Nano, by the inheriting abstract class ```BaseDbContext```. Furthermore, the class ```DefaultDbContext``` derives from ```BaseDbContext```, and your custom data context implementation should derive from that. Both Nano data context implementations, overrides certain aspects of Entity Framework, in order to  extends it's functionality and to circumvent missing features.  

Besides the above, the models in the application needs a corresponding data mapping implementation. This is covered in **[Data Mappings](models-mappings)**.  

### Configuration
The ```Data``` section of the configuration defines the behavior related of data access. The section is serialized into an instance of ```DataOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See **[Appendix - App Settings - Data](app-settings-data)** for details about the app section and the meaning of the variables.
```json
"Data": {
  "BatchSize": "25",
  "UseAudit": true,
  "UseMemoryCache": true,
  "UseSoftDeletetion": true, 
  "ConnectionString": "Server={host};Database={database};Uid={userId};Pwd={password}"
}
```

***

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

***

### Data Provider
Next, choose an implementation of ```IDataProvider```.  

The interface contains a single method ```Configure(...)```, responsible for building the configuration required for the data provider implementation.  

Nano currently supports the following provider types:
* ```MySqlProvider```
* ```InMemoryProvider```
* ```SqlServerProvider```

***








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

***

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

***