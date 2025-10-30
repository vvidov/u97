[📋 Table of Contents](../toc.md)

---

# COM and DCOM

To connect with COM components, Uniface makes use of the Microsoft's DCOM architecture. Uniface includes a COM connector that provides an interface with DCOM, thereby enabling Uniface components to call and be called by COM components.

The COM connector is software that enables Uniface to call out to COM objects and COM clients to call in to Uniface components. Neither side of the conversation needs to know the implementation details of the other side. COM objects appear to be Uniface services and the other way around. 

For call out, Proc code in Uniface components can create an instance of call, and release COM objects when needed. No special knowledge of COM is required in the Proc code; it simply seems as if Proc is calling other Uniface services. 

For call in, the COM connector exposes Uniface services as complete COM objects. COM clients can start, call, and stop services, as required. 

Uniface can also call remote Uniface services through the COM connector. The COM connector enables you to export service signatures to a COM Interface DLL, which can then be installed where required using standard Windows functionality. 

**Subtopics**

  * COM Connector  
With the COM connector, Uniface can call out to COM objects and COM clients can call in to Uniface components. Neither side of the conversation needs to know the implementation details of the other side; COM objects appear to be Uniface services and the other way around. In addition, Uniface can call remote Uniface services through the COM connector. 
  * [Call-Out to COM](Call_out_to_COM.md)  
Using the COM connector, Uniface can call out to COM objects.
  * COM Call-In to Uniface  
To a COM client such as Visual Basic, a Uniface service that is exposed as a COM class appears to be a normal COM class. The calling client does not need to know anything specific about Uniface for the conversation. All Uniface details are hidden from the caller.
  * Uniface COM Configuration Utility  
Use the Uniface COM Configuration utility to configure the COM connector or create COM definitions for specific applications.