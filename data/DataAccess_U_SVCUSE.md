[📋 Table of Contents](../toc.md)

---

# Data Access

Defines how a component entity will access the data storedirectly, or via an entity service.

Attribute | Value  
---|---  
Physical Property Name| U_SVCUSE  
Property Type| choice  
Value | Representation | Description  
---|---|---  
N| DBMS Path| Component accesses the data directly via the path specified in DBMS Path; default. For more information, see DBMS Path.  
E| Entity Service| The entity service specified in Entity Service is used to access data. For more information, see Entity Service.  
  
## Description

On an entity in the application model, this property determines the initial value of the field when it is used as a component entity.

On a component entity, this property initially inherits from the model entity, but it can be overriden by setting it manually.