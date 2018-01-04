The application part of Nano, covers initializing the service and hosting the web-process.  


The interface ```IApplication``` defines an _Application_, and is registered as singleton dependency when building the web-host. The abstract class ```BaseApplication<TConfig>``` defines the top-most application functionality, has an abstract implementation of ```IApplication```, and serves to allow custom ```IConfiguration``` implementation.

Furthermore, it contains a static method ```ConfigureApp```, initializing the Nano framework providers and dependencies. ```DefaultApplication``` is 




### Application Initialization:


```csharp
// program.cs
WebApplication
	.ConfgureApp<MyApplication>()
	.ConfigureServices(x =>
	{
		x.AddDataContext<SqlServerDataProvider, MyDbContext>();
		x.AddEventing<RabbitMqEventing>();
		
		// Add additional services ...
	})
	.Build()
	.Run();

public class MyEntity : DefaultEntity { } // Entity Implementation.
public class MyCriteria : DefaultCriteria { } // Criteria Implementation.
public class MyDbContext : DefaultDbContext { } // DbContext Implementation.
public class MyController : DefaultController<IService, MyEntity> { } // Controller Implementation.
public class MyApplication : DefaultApplication { } // Application Implementation.
```




