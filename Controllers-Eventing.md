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