The ```Nano.Api``` namespace contains a generic facade implementation for accessing controller endpoints. It enables micro-services to easily include dependencies for other micro-services and easily and effective communicate with each other.  
 
The abstract ```Nano.Api.BaseApi``` implementation requires an ```ApiConnect``` passed to it's constructor when initializing. Deriving an implementation, passing the correct api connection properties to the base constructor, allows the concrete api to have a parameterless constructor and be injected into constructors of dependent classes.  

All derived implementations of ```BaseApi``` will automatically be registered in the service collection, and available for dependency injection.  

Basic methods for finding, querying, adding, deleting and updating are inherited.  

#### Examples Implementation:
```csharp 
public class ExamplesApi : BaseApi 
{ 
     // Url: http://localhost:5000/app/examples/Examples/
     public ExamplesApi()  
          : base(new ApiConnect 
              { 
                  App = "Examples", 
                  Host = "127.0.0.1", 
                  Path = "app", 
                  Controller = "Examples", 
                  Port = 80 
               }) 
           { ... } 
} 

public class MyClass 
{ 
     public MyClass(ExamplesApi api)  { ... } 
} 
``` 
 
#### Convention (recommended, not-implemented) 
```Nano.Api``` supports resolving ```ApiConnect``` by convention, eliminating the need to build concrete derived implementations of ```BaseApi``` for all controllers of a micro-service.