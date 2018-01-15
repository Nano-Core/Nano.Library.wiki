Nano uses Entity Framework Core for object-relation mapping and data context interaction.  
Following invoking the ```ConfigureApp()``` method, dependencies for the data provider and data context must be registered, unless no data storage is required by the application.  


#### Data Context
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
#### Configuration
```json
{
  "Data": {
    "BatchSize": "25",
    "UseMemoryCache": true,
    "ConnectionString": "Server=mysql;Database=myDb;Uid=myUser;Pwd=myPassword"
  }
}
```
#### Dependency Injection
```csharp
.ConfigureServices(x =>
{
    x.AddDataContext<MySqlProvider, MyDbContext>(); // Data Provider
})
```
#### Audit
https://github.com/zzzprojects/EntityFramework-Plus