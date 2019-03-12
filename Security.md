### Table of Contents
* [Summary](#summary)
* [Config](#config)
* [Object Model](#object-model)
* [Authentication](#authentication)
* [Authorization](#authorization)
* [Security Manager](#security-manager)

*** 

### Summary
Nano has support for several popular authentication schemes. Authorization is enabled for all controller actions.  

When the application starts, a built-in administrator user is created. The administrator is authorized to invoke any actions of the service, and able to access and use any features. Custom users may be created, having different kind of privileges and rules for authorization, than the administrator.  

The identity model required to manage users, groups, roles, claims and policies, is handled automatically by Nano. No need to manually create tables or other kind of data storage.  

*** 

### Config
The ```Security``` section of the configuration defines behavior related to authentication and authorization in the application. The section is deserialized into an instance of ```SecurityOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings](app-settings) for details about the app section and the meaning of the variables.

##### Security Section
```
"Security": {
  "IsEnabled": false,
  "Jwt": {
    "Issuer": "issuer",
    "Audience": "audience",
    "SecretKey": null,
    "ExpirationInHours": 72
  },
  "User": {
    "AdminUsername": "admin",
    "AdminPassword": "password",
    "AdminEmailAddress": "admin@nobody.com",
    "RequireUniqueEmail": true,
    "AllowedUserNameCharacters": null,
    "DefaultRoles": [
      "reader",
      "writer",
      "service"
    ]
  },
  "SignIn": {
    "RequireConfirmedEmail": false,
    "RequireConfirmedPhoneNumber": false
  },
  "Lockout": {
    "AllowedForNewUsers": true,
    "MaxFailedAccessAttempts": 3,
    "DefaultLockoutTimeSpan": "00:30:00"
  },
  "Password": {
    "RequireDigit": false,
    "RequireNonAlphanumeric": false,
    "RequireLowercase": false,
    "RequireUppercase": false,
    "RequiredLength": 5,
    "RequiredUniqueCharecters": 0
  }
}
```

*** 

### Object Model
When adding the initial database migration snapshot, Nano includes models and mappings related to user identity. The models are based on ```Microsoft.AspNetCore.Identity``` library.  

Nano comes with the following built-in identity model instances.  
* **Users:** ```Admin```.  
* **Roles:** ```Administrator```, ```Service```, ```Writer```, ```Reader```, ```Guest```.  
* **Policies:** ```None```.  

***

### Authentication
Nano currently only supports ```Jwt bearer``` authentication.
Claims are adding to the token based on the user, issuer, audience, secret-key in addition to the claims configured by the identity models.  

Future versions, might include additional authentication schemes, such as ```OAuth```.  

The admin username and password is defined in the security configuration, as shown below. Later, when authenticating and retrieving a Jwt-token, this is the default username and password to use.  
 
```
"Security": {
  "User": {
    "AdminUsername": "admin",
    "AdminPassword": "password",
  }
}
```

See [Controller Authentication](controllers#authentication) for details about how to authenticate with your application.   

***

### Authorization
Nano supports both role-based and policy-based authorization.  

Controllers can be decorated with the ```AuthorizeAttribute```, and allow to override the default authorization and use custom defined roles and policies.  

See [Controller Authorization](controllers#authorization) for details about how to authorization with your application.   

#### Roles
Nano comes with five built-in user roles, as shown below.  
* Guest
* Reader
* Writer
* Service
* Administrator

By default, the 'administrator' and the 'service' role, is authorized to use all controller actions. The 'writer' is allowed to use writable operations, while the 'reader' is only allowed reading operations. The 'guest' user isn't authorized to use any.  

*** 

### Security Manager
The ```SecurityManager```, contains easy access to the underlying Identity implementation. For web applications, the ```SecurityManager``` is invoked when using the different ```AuthController``` actions. For console applications, it's used upon start-up and shutdown of the application process.  

None of the public visible methods of the ```SecurityManager``` implementation, needs to be invoked manually.  

*** 
