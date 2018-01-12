Nano uses Entity Framework Core for object-relation mapping and data context interaction.  
Following invoking the ```ConfigureApp()``` method, dependencies for the data provider and data context must be registered, unless no data storage is required by the application.  

#### Configuration
```csharp
DefaultApplication
  .ConfgureApp<MyApplication>()
  .Build()
  .Run();
```
#### Dependency Injection
```csharp
.ConfigureServices(x =>
{
    x.AddDataContext<MySqlProvider, MyDbContext>(); // Data Provider
})
```

