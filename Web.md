### Table of Contents
* [Summary](#summary)
* [Configuration](#configuration)
* [Injected Services](#injected-services)

*** 

### Summary
The ```WebApplication``` derives from ```DefaultApplication```.  
As the names states, the implementation is for web based applications.  

##### Sample implementation
```csharp
public class Program
{
    public static void Main()
    {
        WebApplication
            .ConfigureApp()
            .ConfigureServices(x =>
            {
                // Additional dependencies...
            })
            .Build()
            .Run();
    }
}
```

*** 

### Configuration
The ```Web``` section of the configuration defines behavior related to the application. The section is deserialized into an instance of ```WebOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings](app-settings) for details about the web section and the meaning of the variables.

##### Web Section
```json
  "Web": {
    "CompatabilityVersion": "Version_2_2", 
    "Hosting": {
      "Root": "api",
      "Ports": [
      ],
      "PortsHttps": [
      ],
      "AllowedOrigins": [
      ],
      "UseHttpsRewrite": false,
      "UseHttpsRequired": false,
      "UseForwardedHeaders": true, 
      "UseResponseCompression": true, 
      "Hsts": {
        "IsEnabled": false, 
        "MaxAge": null,
        "UsePreload": false,
        "IncludeSubdomains": false 
      },
      "Cache": {
        "IsEnabled": true, 
        "MaxSize": 1024,
        "MaxBodySize": 102400,
        "MaxAge": "00:20:00"
      },
      "Robots": {
        "IsEnabled": false, 
        "UseNoIndex": false,
        "UseNoFollow": false,
        "UseNoSnippet": false,
        "UseNoArchive": false,
        "UseNoOdp": false,
        "UseNoTranslate": false,
        "UseNoImageIndex": false
      },
      "Session": {
        "IsEnabled": true, 
        "Timeout": "00:20:00"
      },
      "HealthCheck": {
        "EvaluationInterval": 10,
        "FailureNotificationInterval": 60,
        "UseHealthCheck": true,
        "UseHealthCheckUI": true,
        "WebHooks": [
        {
          "Name": null,
          "Url": null,
          "Payload": null
        }] 
      },
      "Certificate": {
        "Path": null,
        "Password": null
      },
      "ReferrerPolicyHeader": "Disabled",
      "FrameOptionsPolicyHeader": "Disabled",
      "XssProtectionPolicyHeader": "Disabled"
    },
    "Documentation": {
      "Contact": {
        "Name": null,
        "Email": null,
        "Url": null
      },
      "License": {
        "Name": null,
        "Url": null
      }
    }
  }
```

*** 

### Injected Services
When building the ```WebHost```, dependencies related to hosting is configured and initialized. This evolves around defining the process and environment in which the application is executing in.  

##### Dependencies:  
* ```Nano.Web.WebOptions```  

For a full list of services and dependencies, see [[Injected Dependencies]]

***