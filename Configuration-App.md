The ```App``` section defines configuration for hosting, environment and application.  

The section of the configuration is loaded into and instance of ```AppOptions```, and added as singleton dependency in the ```IServiceCollection``` during application initialization.  

### Variables
**```Name```**  
The name of the application.  
Used with swagger-gen documentation.  

**```Summary```**:  
A summary description of the application.  
Used with swagger-gen documentation.  

**```Version```**  
The current version of the application.  
Used with swagger-gen documentation.  

**```License```**:  
The license information associated with the application.  
Used with swagger-gen documentation.  
* **```Name```**: The name of the license.   
* **```Url```**: Reference to the license of the application.  

**```Hosting```**  
The configurable hosting parameters.  
* **```Root```** The root path of application routing. ```http://0.0.0.0/{root}/```.  
* **```Ports```** The ports that the application will be configured to listen and respond to.  

**```Cultures```**  
The cultures supported by the application for requests and user-interface.  
* **```Default```**: The default locale.  
* **```Supported```**: Other supported locales.  

### Config Section
The ```App``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed.  
```json
{
 "App": {
    "Name": "Application",
    "Summary": null,
    "Version": "1.0.0",
    "License": {
      "Name": null,
      "Url": null
    },
    "Hosting": {
      "Root": "api",
      "Ports": [
      ]
    },
    "Cultures": {
      "Default": "en-US",
      "Supported": [
        "en-US"
      ]
    }
  }
}
```
