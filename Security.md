### Table of Contents
* [Summary](#summary)
* [Config](#config)

*** 

### Summary
Nano ships with both authentication and authorization.  


 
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

### Identity (Users, Groups Roles, Policies)
Roles = "Administrator, Service, Writer, Reader, Guest")


*** 


