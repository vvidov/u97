[📋 Table of Contents](../toc.md)

---

# Self-Contained

Indicates whether the component can run on a server without reference to global objects or user interface. 

Attribute | Value  
---|---  
Physical Property Name| USCONTAINED  
Property Type| boolean  
  
## Description

If selected, this service or report should be self-contained. Compile errors are generated for attempts to reference general variables, global objects, or restricted Proc statements and functions. 

Otherwise, this service or report does not need to be self-contained and the compiler does not check for such references 

A component running remotely executes in the environment of its Application Server. This means that it accesses global objects (in UAR files, DOL, or UOBJ.TEXT) located in the installation directory for that Application Server. This does not necessarily contain the same global objects available to the client application. 

When a service or report that is not self-contained runs in the Application Server environment, the difference in global objects can lead to problems that are difficult to detect.