Overview of Eventing

Entity Change tracking events: 

Add Publish attribute to class / method and a standard Foreign Key event will be published with { Id, Type, } 

 

Add Subscribe attribute to class / method to automatically subscribe to these published event.  

 

The events are published as Direct, so only one service reacts. Same method is executed in the service and a foreign key record is stored in the remote service. 

Custom Event publish / subscribe: 
Publish: Overload Controller methods, or add new methods to default controllers and use the IEventingProvider through dependency injection and publish the custom event. 


Subscribe: Register IEventHandler<TEvent> implementations when configuring services in the Application. Implement the required Callback method, to handle consumption of the message received. 

NOTE: The IEVentingProvider registration must be done after the data context registration, otherwise support for annotated eventing will be omitted. Basically  



IEventHandler implementations should not be placed in any shared assembly used by other nano-services, as they will get registered during application startup. 

```csharp
.ConfigureServices(x =>
{
    x.AddEventing<EasyNetQProvider>(); // Eventing Provider
})
```


### Event Handlers





#### Nano Dependencies
* ```Nano.Eventing.EventingOptions```
* ```Nano.Eventing.Interfaces.IEventing```
* ```Nano.Eventing.Interfaces.IEventingProvider```
* ```Nano.Eventing.Interfaces.IEventingHandler<>```
