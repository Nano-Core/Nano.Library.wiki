Models represents data points in the application.   

#### Table of Contents
* [Summary](#summary)
* [Base](#summary)
* [Data Mappings](#data-mappings)
* [Import Annotations](#import-annotations)
* [Eventing Annotations](#eventing-annotations)

*** 

### Summary
Models, also referred to as entities, are data points in the application. They are mapped to tables, and their properties to columns, in the database. Nothing about that is different from regular applications, though Nano provides a set of abstractions and interfaces, to define the outline and control the behavior of the models.  

Depicted below, is a diagram showing the structure of Nano object model, from which application models can be derived and defined. Throughout the next sections, the key aspects of models in Nano is thoroughly explained. As always, when building the data model, emphasize on mapping the in-real-life objects as closely as possible, in the application. Remember, the system has to reflect the business, and not the business conforming to the system.  

##### Interfaces
Each operation requires a model to implementing an interface for allowing to use the method. For ```IEntityCreatable``` is required for a model to be passed to the ```IService.Add(...)```. ```DefaultEntity``` implements all required interfaces, which ```IEntityCreatable```, ```IEntityUpdatable``` and ```IEntityDeletable```. That way it's possible to implement read-only models.  
![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Interfaces.png)

##### Base Classes
![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Classes.png)

### Data Mappings
Nano uses Entity Framework for mapping models to database tables.  
The [Data Context](Data#data-context) defines the class for managing the database session, and as explained associates models with their mappings, through the ```OnModelCreating(builder)``` method.  

The mapping implementations themselves, look as this.  
```csharp
public class MyEntityMapping : DefaultEntityMapping<MyEntity>
    where TEntity : DefaultEntity, IEntityIdentity<Guid>
{
    public override void Map(EntityTypeBuilder<MyEntity> builder)
    {
        base.Map(builder);

        // EF Mapping code.
    }
}
```
And for the sake of clarity, the overridden  ```OnModelCreating(builder)``` method snippet is shown below, as well.
```csharp
protected override void OnModelCreating(ModelBuilder builder)
{
    base.OnModelCreating(builder);

    builder
        .AddMapping<MyEntity, MyEntityMapping>();
}
```

### Import Annotations
```DataImportAttribute(Uri)``` 

### Eventing Annotations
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


