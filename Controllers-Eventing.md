
### Publish 
Publish event contracts from a controller action, either by overriding an inherited method or by adding a custom method to the controller.  
The ```IEventing``` is a registered dependcy and injected into the constructor of ```DefaultController```, and resolved at runtime when the method action executes.

```csharp
public override async Task<IActionResult> Create([FromBody][FromForm][Required]ExampleEntity entity, CancellationToken cancellationToken = new CancellationToken())
        {
            var task = base.Create(entity, cancellationToken);

            await task.ContinueWith(x =>
            {
                if (x.IsFaulted || x.IsCanceled)
                    return;

                var @event = new ExampleCreatedEvent
                {
                    Id = entity.Id,
                    PropertyOne = entity.PropertyOne,
                    PropertyTwo = entity.PropertyTwo
                };

                this.Eventing.Publish(@event);
            }, cancellationToken);

            return await task;
        }
```

### Subscribe 
Implement event contract class and a concrete implementations of ```IEventingHandler```, implement the generic callback method with your event contract. Share
the model implementation across services and publish events from one service, and consume in another.  
All event handlers implementing ```IEventHandler<TEvent>```, gets confgired to listen and handle any incoming events from the eventing provider.




