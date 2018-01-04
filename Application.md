The application part of Nano, covers initializing the service and hosting the web-process.  

The interface ```IApplication``` defines an application, and is registered as singleton dependency when building and running the application. The abstract class ```BaseApplication<TConfig>``` defines the top-most application functionality, has an abstract implementation of ```IApplication```, and serves to allow custom ```IConfiguration``` implementation through the generic constraint. The ```DefaultApplication``` derives from ```BaseApplication<IConfiguration>```, using the default .NET Core ```IConfiguration``` implementation. It has concrete implementation of ```IApplication```, and contains a static method called ```ConfigureApp```, that initializes the Nano framework providers and dependencies.  

### Start-Up:
As mentioned, the ```DefaultApplication``` is responsible for initializing the Nano library and it's features into your application. The implementation is similar to the standard ```startup.cs```, and that class is expected by .NET to be located in the start-up project, why the ```DefaultApplication``` can't be used directly to run your service, as it's located within Nano.  
Instead, a derived application / start-up class must be implemented. as shown below.
```csharp
// Application Implementation.
public class MyApplication : DefaultApplication 
{ 

}
```
Nothing more is needed. Simply the application implementation needs to be located in your assembly.  

### Build and Run:
After implementing your application, the ```program.cs``` class must be altered to initialize and execute your service, and the Nano features. Add the following to the static ```Main()``` method.
```csharp
DefaultApplication
    .ConfgureApp<MyApplication>()
    .Build()
    .Run();
```

