App section of ```appsettings.json```, and description of variables.  
The values of all variables is shown with default values.  

### Section
```json
"App": {
  "Name": "Application",
  "Description": null,
  "Version": "1.0.0",
  "TermsOfService": null, 
  "Contact": {
    "Name": null,
    "Email": null,
    "Url": null
  },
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
```

***

### Variables
**```Name```**  
The name of the application.  
Used with swagger-gen documentation.  

**```Description```**:  
A description of the application.  
Used with swagger-gen documentation.  

**```Version```**  
The current version of the application.  
Used with swagger-gen documentation.  

**```TermsOfService```**  
The terms of service associated with the application.  
Used with swagger-gen documentation.  

**```Contact```**:  
The contact information of the person or organization.  
Used with swagger-gen documentation.  
* **```Name```**: The contact name.
* **```Email```**: The contact email address.
* **```Url```**: The contact url (if any).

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

***