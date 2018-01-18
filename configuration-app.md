The app section defines application related settings.  
Default values listed.  Only value that should be specified is ```Name```, which is used as part of routing and documentation.  

### Config Section
```json
{
  "App": {
    "Name": null,
    "Version": "1.0.0",
    "Description": null,
    "TermsUrl": null,
    "LicenseUrl": null,
    "Cultures": {
      "Default": "en-US",
      "Supported": [
        "en-US"
      ]
    },
    "Hosting": {
      "Root": "api"
      "Ports": [
        80, 
        5000
      ]
    }
  }
}
```
**Name**:  
The name of the application.  
Used by routing for base path of all controllers. Format: ```http://0.0.0.0/{root}/{name}```.  
Also Used with api-doc.  

**Version**: 
The current version of the application. Used with api-doc.  

**Description**: 
A summary description of the application. Used with api-doc.  

**TermsUrl**:
A link to the terms of service covered by the application. Used with api-doc.  

**LicenseUrl**:
A link to the license associated with the application. Used with api-doc.  

**Cultures** 
* **Default**: The default locale.
* **Supported**: Other supported locales.

**Hosting** 
* **Root**: The root path of application routing. ```http://0.0.0.0/{root}/```.  
* **Ports** The ports that the application will listen and responding to. Multiple ports supported.
   


