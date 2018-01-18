The ```App``` section of the configuration is loaded into and instance of ```AppOptions```.  
It's added to the ```IServiceCollection``` and injected into the ```IApplication``` implementation on startup.



### Config Section
The app section should look as below.  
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
        80
      ]
    },
    "Cultures": {
      "Default": "en-US",
      "Supported": [
        "da-DK",
        "en-US"
      ]
    },
    "Documentation": {
      "Name": null,
      "Terms": null,
      "Description": null,
      "License": {
        "Name": null,
        "Url": null
      }
    }
  }
}
```
### Config Variables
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
* **```Name```**: The name of the license. Used with swagger-gen documentation.  
* **```Url```**: Reference to the license of the application. Used with swagger-gen documentation.  

**```Hosting```**  
* **```Root```** The root path of application routing. ```http://0.0.0.0/{root}/```.  
* **```Ports```** The ports that the application will listen and responding to. Multiple ports supported (Array).  

**```Cultures```**  
* **```Default```**: The default locale.  
* **```Supported```**: Other supported locales.  