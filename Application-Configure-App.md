The ```ConfigureApp<TApplication>()``` method configures the hosting, environment, services and so on.  

### Configuration
Frist, an instance of ```IConfiguration``` is created, registering the configuration from ```appsettings.{environment}.json```, from environment variables or from command-line arguments (```params string[] args```). The created instance is associated with the ```WebHostBuilder```.  

### Hosting and Environment 
Other hosting, environment and configuration related services are configured as shown below.
* Using kestrel, ```.UseKestrel()```
* Setting content root, ```.UseContentRoot(path)```
* Setting environment, ```.UseEnvironment(environment)```
* Registering configuration instance, ```.UseConfiguration(configuration)```
* Registering url's, ```.UseUrls(urls)```
* Configuring shutdown timeout, ```.UseShutdownTimeout(10)```
* Enabling capture startup errors, ```.CaptureStartupErrors(true)```

### Service Dependencies
Many application parts belonging to both Nano and to various third-party service providers, gets injected and configured when the application is being defined and built.  
* Api Client (rpc), ```.AddApi()```.
* Session Management, ```.AddSession()```.
* Version Management, ```.AddVersioning()```.
* Documentation Generation (Swagger), ```.AddDocumentation()```.
* Static Files, ```.UseStaticFiles()```.
* Response Compression (gzip), ```.AddGzipCompression()``` and ```.UseResponseCompression()```.
* Exception Handling, ```.AddHttpExceptionHandlingMiddleware()```.
* Http Forward Headers, ```.UseForwardedHeaders()```.
* Http Context Logging , ```.AddHttpContextLoggingMiddleware()```
* Http Request Identifier, ```.AddHttpRequestIdentifierMiddleware()```
* Http Content Type Negotiation, ```.AddHttpContentTypeMiddleware()```. ```json```, ``html````, ```xml```. ```text```.
* Mvc Route Mapping (default), ```.MapRoute(...)``` - ```/{controller=Home}/{action=Index}/{id?}```.
* Mvc Entity Identity Json Serializer, 
* Mvc Query Criteria Model Binder Provider, ```typeof(QueryModelBinderProvider)```. Model binding for ```Query<TCriteria>```.
* Various application parts, services, components and assembly defined dependencies.



   //.AddJsonOptions(y =>
                //{
                //    y.SerializerSettings.NullValueHandling = NullValueHandling.Ignore;
                //    y.SerializerSettings.ReferenceLoopHandling = ReferenceLoopHandling.Ignore;
                //    y.SerializerSettings.PreserveReferencesHandling = PreserveReferencesHandling.None;
                //    y.SerializerSettings.ContractResolver = new DefaultEntityContractResolver<Guid>(); // FEATURE: Resolve JsonContractResolver as injected service.
                //})



A full overview of available services and dependencies is available here: [Appendix: Injected Dependencies](injected-dependencies).