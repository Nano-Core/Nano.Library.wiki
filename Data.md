Nano uses Entity Framework Core for object-relation mapping and data context interaction.  
Following invoking the ```ConfigureApp()``` method, dependencies for the data provider and data context must be registered, unless no data storage is required by the application.  

```csharp
DefaultApplication
  .ConfgureApp<MyApplication>()
  .Build()
  .Run();
```

```csharp
.ConfigureServices(x =>
{
    x.AddLogging<SerilogProvider>(); // Logging Provider
    x.AddDataContext<MySqlProvider, MyDbContext>(); // Data Provider
    x.AddEventing<EasyNetQProvider>(); // Eventing Provider
})
```

