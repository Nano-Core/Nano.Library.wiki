### Table of Contents
* [Summary](#summary)
* [Configuration](#configuration)
* [Eventing Provider](#eventing-provider)
* [Dependency Injection](#dependency-injection)
* [Null Eventing](#null-eventing)

*** 

### Summary
Nano supports different ways of publishing and subscribing to events.  

Adding eventing annotations to model implementations, provides a way of synchronizing entities between applications. Additionally, custom event models can be implemented and published, and consumed through subscriptions.  

The ```ILoggingProvider``` is registered during startup, and the implementing type defines the eventing provider used in the application. Furthmore, the interface ```IEventing``` is registered as well, and defines the entry to publishing and subscribing to events.  

*** 

### Configuration
The ```Eventing``` section of the configuration defines the behavior of eventing (message queuing) in the application.  

The section is serialized into an instance of ```EventingOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings - Eventing](app-settings-eventing) for details about the section and the meaning of the variables.  

##### Eventing Section
```json
"Eventing": {
  "Host": null,
  "VHost": null,
  "Port": 5672,
  "AuthenticationCredential": {
    "Username": null,
    "Password": null
  },
  "UseSsl": false,
  "Timeout": 30,
  "Heartbeat": 0
}
```
 
***

### Eventing Provider
Nano provides several eventing providers (and more added on request), so usually there is no need to implement a custom data provider for your application.  

Eventing providers implements the interface ```IEventingProvider```. It contains a single method ```Configure(...)```, that is responsible for handling any configuration and setup required for the eventing provider.  

The eventing providers currently supported by Nano, can be referenced in the [Appendix - Supported Providers](supported-providers).  

*** 

### Dependency Injection
The eventing provider must be registered as dependencies.
Invoke the method ```.AddEventing<TProvider>();```, using the eventing provider implementation as generic type parameters.

##### Sample Implementation
```csharp
.ConfigureServices(x =>
{
    x.AddEventing<EasyNetQProvider>();
})
```

##### Injected Dependencies
* ```Nano.Eventing.EventingOptions```
* ```Nano.Eventing.Interfaces.IEventing```
* ```Nano.Eventing.Interfaces.IEventingProvider```
* ```Nano.Eventing.Interfaces.IEventingHandler<>```  

For a full list of supported dependencies, see [Appendix: Injected Dependencies](injected-dependencies).

*** 

### Null Eventing
By default, ```IEventing``` resolves to ```NullEventing```, which as the name indicates doesn't publish or subscribe to anything. Registering an eventing provider dependency, will override the ```NullEventing``` with the configured eventing provider implementation.  

***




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




