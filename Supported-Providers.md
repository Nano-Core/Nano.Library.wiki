Providers are application scoped dependencies, that are common for all applications. They are injected when building the ```WebHost```, and registers dependencies and initializes 

Nano Supports the following provider types and implementations:  
#### Data  
* ```MySqlProvider```
* ```SqlServerProvider```

#### Logging
* ```SerilogProvider```

#### Eventing
* ```RabbitMqProvider```
* ```GooglePubSubProvider```