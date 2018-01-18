This ```Eventing``` section defines the behavior of eventing (message queueing) in the application.  

The section of the configuration is loaded into and instance of ```EventingOptions```, and added as singleton dependency in the ```IServiceCollection``` during application initialization.  

### Variables
**```Host```**  
The url or ipaddress of the eventing host.  

**```VHost```**  
The virtual host, if any.  

**```Port```**  
The port number.  

**```AuthenticationCredential```**  
The authentication credentials required when connecting to the host. 
* **```Username```** The namespace.  
* **```Password```**  the log-level override for the namespace.  

**```UseSsl```**  
Whether to use ssl when connecting to the eventing provider.  

**```Timeout```**  
The connection timeout.  

**```Heartbeat```**  
The number of seconds between application sending heartbeat to eventing provider.  
A value of zero means disabled.

### Config Section
The ```Eventing``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed.  
```json
{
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
}
```