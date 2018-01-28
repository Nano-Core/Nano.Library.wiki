Many situations in building micro-services, demands one service to publish and other service subscribing to an event. This isn't revolutionary, and popularly referred to as public / subscribe pattern within message queuing. Often, and when the business domain is divided correctly, the interchange of information between services, can be limited to a notification of a change to a model.  

Nano supports model annotation, for automatic event handling for publish and subscribe.  
In it's essence, the annotations can be perceived as a foreign-key constraint between services.

### Entity Event.
The entity event, defines the data send or received when using eventing annotations.
```csharp
public class EntityEvent
{
    public virtual object Id { get; set; }
    public virtual string RoutingKey { get; set; }
    public virtual EntityState State { get; set; }
}
```
### Publish
When annoting with the ```PublishAttribute```, the model will be published through the registered ```IEventingProvider``` dependency. 
```csharp
[Publish]
public class MyEntity : DefaultEntity
{

}
```

### Subscribe
The ```SubscribeAttribute``` ensures a published ```EntityEvent``` is received by the subscribing service.
```csharp
[Subscribe]
public class MyEntity : DefaultEntity
{

}
```
When a service receives an annotated event that is subscribes to, the build-in ```EntityEventHandler``` is instantiated and its ```CallbackAsync(...)``` is invoked. The handler resolves the ```IService``` dependency, and changes the event accordingly. The service needs a model with the same name, and will share the same primary key. The benefit is that each of the services using a particular model, can associate their own data points as needed, and the same global identifier remains across all services.


