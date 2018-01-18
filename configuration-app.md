The app section defines application related settings.  
Default values listed.  Only value that should be specified is ```Name```, which is used as part of routing and documentation.  

Application middleware, hosting, documentation and versioning are among the areas configured from the app section.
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
      "Ports": [
        80, 
        5000
      ],
      "Path": "api"
    },
    "Switches": {
      "EnableSession": true,
      "EnableDocumentation": true,
      "EnableGzipCompression": true,
      "EnableHttpContextLogging": true,
      "EnableHttpContextIdentifier": true,
      "EnableHttpContextLocalization": true
    }
  }
}
```

