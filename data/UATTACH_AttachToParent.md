[📋 Table of Contents](../toc.md)

---

# Attach to Parent

Indicates whether the component is in attached mode

Attribute | Value  
---|---  
Physical Property Name| UATTACH  
Property Type| boolean  
  
## Description

If selected, the new component becomes a child of the current component. 

Otherwise, the new component becomes an independent component, a child of the application screen. 

You can override detached mode at run time by using the /attached switch in the newinstance Proc statement. 

**Related Information**  

[newinstance](newinstance.md "Creates a new instance of a component.")