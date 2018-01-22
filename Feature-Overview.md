Nano consists of features .  
Nano features a lot of features, commonly required and used by applications.  
This ranges from data context interface, logging, configuration, documentation, services, routing, versioning, controllers and much more. Below is a non-exhausted list of features covered by Nano.

#### Providers
* Data - Data storage provider and model to data context mapping.
* Logging - Logging provider and output sink.
* Eventing - Message queuing. Publish / subscribe topology. 

#### Application (Nano)
* Application - Startup class, ```startup.cs```. Derive from ```DefaultApplication```.
* Controllers - Application http endpoints, annotated model state validation. Derive from ```DefaultController```.
* Services - Generic service interface interacting with the data context. Unit-of-work pattern, scoped transaction, annotated event publication.
* Data Context - Repository implementation, storage integration (CRUD), model mapping registration. Derive from ```DefaultDbContext```.
* Models - The entities of the application. Derive from ```DefaultEntity```.
* Models Mappings - The mappings of models and their properties to the data context. Derive from ```DefaultEntityMapping```.
* Query Criteria - The contract for querying models of a controller. Includes Pagination, Ordering and custom Criteria implementation. Derive from ```DefaultQueryCriteria```.  

#### Supported Aspects
* Api Client - Adds api client (rpc) dependencies.
* Api Versioning - Adds versioning, using request header.
* Api Documentation - Swagger, Swashbuckle.
* Http Cross-Origin Resource Sharing (CORS) - All policies allowed.
* Http Session - Adds session state.
* Http Static Files - Static web files.
* Http Localization - Requests and views.
* Http Forwarded Headers - Forward headers on redirect.
* Http Context Logging - Http context value logging.
* Http Context Exception Handling - Internal server error when exception is thrown. 
* Http Content Type - Support Xml, Json, Html and text.
* Http Request Routing - Default routing.
* Http Request Identifier - Add "RequestId" to http response header.
* Http Request / Response Compression - Gzip compression.
* Build / Migrate Database - Deploy database and migration changes.
