[📋 Table of Contents](../toc.md)

---

# Execution Type

Determines whether the component instance runs synchronously or asynchronously. 

Attribute | Value  
---|---  
Physical Property Name| UEXECTYP  
Property Type| choice  
Value | Representation | Description  
---|---|---  
S| Synchronous| Component is executed synchronously  
O| Asynchronous| Component is executed asynchronously  
  
## Description

For Uniface components, this definition overrides the communication default specified in component properties. 

For all component implementations, you can override this definition using the newinstance statement with the switches /sync or /async. 

**Related Information**  

[newinstance](newinstance.md "Creates a new instance of a component.")