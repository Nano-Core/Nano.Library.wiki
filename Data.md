Data access management in Nano.  
That includes database creation, transaction management and object-relation-mapping.

#### Table of Contents
* **[Summary](#summary)**
* **[Configuration](#configuration)**
* **[Data Context](#data-context)**
* **[Data Provider](#data-provider)**
* **[Data Model Mappings](#data-model-mappings)**
* **[Data Dependencies](#data-dependencies)**

*** 

### Summary
Nano uses Entity Framework Core for managing object relation mapping, and handling data contexts within the application.  The main parts of data in Nano, evolves around the data provider and the data context.  

The ```IDataProvider``` is registered during startup, and the implementing type defines the data provider used in the application.  

The ```DbContext``` of Entity Framework is used in Nano, by the inheriting abstract class ```BaseDbContext```. Furthermore, the class ```DefaultDbContext``` derives from ```BaseDbContext```, and your custom data context implementation should derive from that. Both Nano data context implementations, overrides certain aspects of Entity Framework, in order to  extends it's functionality and to circumvent missing features.  

Besides the above, the data context and the data provider must be initialized during application startup, and models mapped to corresponding data mapping implementations.  

***

### Configuration
The ```Data``` section of the configuration defines the behavior related of data access. The section is serialized into an instance of ```DataOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See **[Appendix - App Settings - Data](app-settings-data)** for details about the app section and the meaning of the variables.  

##### Data Section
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
Create the data context implementation, by deriving a class from ```DefaultDbContext```.  

Later, associations between models and their mappings will be declared in the method ```OnModelCreating(...)```. Remember to invoke base class method!

##### Sample Implementation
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
        }
    }
}
```

***

### Data Provider
Nano provides several data providers (and more added on request), so usually there is no need to implement a custom data provider for your application.  

Data providers implements the interface ```IDataProvider```. It contains a single method ```Configure(...)```, that is responsible for handling any configuration and setup required for the data provider.  

The data providers currently supported by Nano, can be referenced in the **[Appendix - Supported Providers](supported-providers)**.  

***

### Data Model Mappings
The models in the application, needs to be mapped and known to the data context.  

When having both the model and the mapping, those needs to be associated. In the overridden method ```OnModelCreating(...)``` of the data context implementation, the method ```.AddMapping<MyEntity, MyEntityMapping>()``` to be invoked for each model / mappings pair in the application.  

The details about model mappings is covered in **[Model Data Mappings](models-mappings)**.  

##### Sample Implementation 
```csharp
 protected override void OnModelCreating(ModelBuilder builder)
        {
            base.OnModelCreating(builder);

            builder
                .AddMapping<MyEntity, MyEntityMapping>();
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





### Data Features
Caching, importing, creating, migration.

***