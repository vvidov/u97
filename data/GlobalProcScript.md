[📋 Table of Contents](../toc.md)

---

# Global Proc

Global Proc modules provide common functionality that can be invoked from any application component at runtime. 

Global Proc modules are development objects that are defined in a library. They consist of Proc entries (defined with the entry statement) that can be invoked by an application component using the call Proc statement.

To define Include Proc, choose Editors ► Library ► Procs.

Unlike Include Proc, which injects a copy of the code during compilation, the use of Global Proc enforces a runtime dependency. At runtime, components that call global Proc entries must have access to the runtime library containing the entries. For this reason, it is usually preferable to use Include Proc. 

**Related Information**  

[call](call.md "Execute the specified entry or global Proc.")

Include Proc