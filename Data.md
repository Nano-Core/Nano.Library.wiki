Nano uses ```EntityFrameworkCore``` 

for managing data in the application.  


data context for the applicationmodel mapping and .  

Following invoking the ```ConfigureApp()``` method, dependencies for the data provider and data context must be registered, unless no data storage is required by the application.  


#### Data Context
First, implement a data context class deriving from ```DefaultDbContext```, as shown below.  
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

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);

            // model mappings...
        }
    }
}
```
No more than the above is required.  
Later model implementations will be mapped to tables, and properties to columns, in the database.

#### Dependency Injection
```csharp
.ConfigureServices(x =>
{
    x.AddDataContext<MySqlProvider, MyDbContext>(); // Data Provider
})
```
#### Audit
By enabling ```UseAudit``` in appsettings data section, audit tracking is enabled for all entities deriving from ```IEntity```. Two tables are created (even if audit is disabled) to store changes to entities.
* ```__EFAudit```
* ```__EFAuditProperties```

The frist, contains a row for each change made to an entity, while the second stores one row for each property of the entity.  

The audit implementation is based on the [EntityFramework Plus](https://github.com/zzzprojects/EntityFramework-Plus).
* Annotations, Include / Exclude
* Includes all ```IEntity``` types and all properties by default

Auditting is by default enabled for all Nano entities, but are saved asynchronously as background tasks when data context saves changes, and as a result doesn't impact the responsiveness of the application, but could increases server ressource usage slightly.


#### Migration



DbContext
BaseDbContext
DefaultDbContext
AddDistributedMemoryCache
Audit / Transaction log
Create Database
Migrate Database
Supported providers
