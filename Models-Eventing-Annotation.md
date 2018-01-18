Add Publish attribute to class / method and a standard Foreign Key event will be published with { Id, Type, } 
Add Subscribe attribute to class / method to automatically subscribe to these published event.  
NOTE: The IEVentingProvider registration must be done after the data context registration, otherwise support for annotated eventing will be omitted. Basically  


