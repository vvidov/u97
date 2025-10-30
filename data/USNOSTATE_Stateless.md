[📋 Table of Contents](../toc.md)

---

# Component is Stateless

Defines the component whether the component is stateless.

## Description

When a component that has state is executed on a server, the server remembers instances that are associated with the component. When an operation on a component instance is subsequently activated (by the activate Proc statement), it can use information retrieved earlier in the same component instance. 

When a stateless component is executed on a server, a subsequent request is processed as if the component had just been initialized. 

![Note icon](../images/note_icon.gif)Note: This property is not applicable for stored procedures, and for Java, C, and Uniface components that are executed locally or over Uniface middleware. 

**Related Information**  

[activate](activate.md "Starts an operation on a specified component.")