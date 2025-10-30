[📋 Table of Contents](../toc.md)

---

# Drop Component from Memory

Indicates whether to drop the component definition from the component stack in memory. 

Attribute | Value  
---|---  
Physical Property Name| UDROPCOMPONENT  
Property Type| boolean  
Default value| false  
  
## Description

By default, component definitions remain in the component stack until the user exits the application. This guarantees a fast response when components are executed more than once. 

If the component instance will not be used frequently, select this property to avoid unnecessary use of memory. It is also useful for small components for which the difference in loading time from disk, as opposed to memory, is negligible. 

**Related Information**  

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")