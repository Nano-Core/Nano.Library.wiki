### Table of Contents
* [Summary](#summary)
* [Config](#config)
* [Authentication](#authentication)
* [Authorization](#authorization)

*** 

### Summary
Nano supports several popular authentication schemes, and has authorization enabled for all controller actions. During start-up, a built-in administrator is created. The administrator is authorized to invoke any actions of the service. Custom application users may be created, having different kind of privileges and rules for authorization, than the administrator.  

The identity model required to manage users, groups, roles, claims and policies, is handled automatically by Nano. No need to manually create tables or other kind of data storage.  


*** 

### Config
The ```Security``` section of the configuration defines behavior related to authentication and authorization in the application. The section is deserialized into an instance of ```SecurityOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings](app-settings) for details about the app section and the meaning of the variables.

##### Security Section
```
"Security": {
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
    "AllowedUserNameCharacters": null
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

### Authentication
Nano supports different schemes for authentication.  
Jwt bearer token is recommended, and is also default.

Supported Schemes
* jwt
* Basic (
* OAuth

### Authorization

##### Role-based 

##### Policy-based 

Policy-based authorization
External support (Facebook, Google)
Disable authentication / authorization.

*** 

### Identity (Users, Groups Roles, Policies)
Roles = "Administrator, Service, Writer, Reader, Guest")


*** 


