[📋 Table of Contents](../toc.md)

---

# Keep Data in Memory

Indicates whether the form data is kept in memory when the form is closed. 

Attribute |  Value  
---|---  
Physical Property Name| UKEEPDATA  
Property Type| boolean  
Default value| false  
  
## Description

By default, Uniface drops data in the form from memory when the form is closed. 

For forms executed with the run command, if Keep data in memory is selected, the data is still present in the component when the component runs again. This is useful if your application continually uses the same data and you do not want to waste I/O processing time by retrieving and formatting the data each time the component runs. 

Keep data in memory works within a parallel transaction (that is when newinstance uses transaction=true), but data is dropped from the component when this transaction ends. 

![Note icon](../images/note_icon.gif)Note: It is recommended that you only select this property in forms executed by the run command. It is not intended for components that are instantiated and executed with newinstance and activate.

**Related Information**  

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")