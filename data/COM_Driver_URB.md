[📋 Table of Contents](../toc.md)

---

# COM Connector

With the COM connector, Uniface can call out to COM objects and COM clients can call in to Uniface components. Neither side of the conversation needs to know the implementation details of the other side; COM objects appear to be Uniface services and the other way around. In addition, Uniface can call remote Uniface services through the COM connector. 

The COM connector implements the following facilities within Uniface: 

  * Export service signatures to a COM Interface DLL. 

  * Install the exported service type library into the Microsoft Windows Registry. The Registry is a list of installed COM classes that is maintained on each Microsoft Windows workstation. A registry entry includes information on how to locate and load the COM object. 

The exported service type libraries are installed with the REGSVR32.EXE program, a standard Microsoft Windows program. For example, to install the service definitions contained in the file SERVS.DLL, enter the following: 

REGSVR32 SERVS.DLL

  * Allow Proc to call out to COM objects. 4GL code is able to create an instance of call, and release COM objects when needed. No special knowledge of COM is required in the Proc code; it simply seems as if Proc is calling other Uniface services. 

  * Allow COM clients to call in to Uniface services. The COM connector exposes Uniface services as complete COM objects. Clients can start, call, and stop services, as required. 

**Subtopics**

  * Type Library  
A type library is a binary version of an Interface Definition Language (IDL) file, providing complete information about the interfaces of a COM object. It contains a binary description of the interfaces exposed by a component, defining the methods along with their parameters and return types.
  * [COM and Uniface Parameter Data Types](COM_and_UNIFACE_parameter_data_types.md)  
Converting Uniface parameter data types to and from the COM environment has both a static and dynamic nature. When you export a COM Interface DLL, the data types of the signature definitions must be matched to the appropriate COM types, taking into account the users implementation selections. At runtime, both Uniface and COM allow the user to pass variants for parameters, so the connector can dynamically convert data types, within reason. 
  * Handles for Communicating With COM Objects  
The handle data type in Uniface provides a mechanism to communicate with external objects via COM. 
  * Configuring Uniface for COM Support  
The Uniface COM connector allows Proc code to call out to COM objects, and COM clients to call in to Uniface components, without either side of the conversation knowing the implementation details.
  * Configuring the COM Connector  
The COM connector provides full COM connectivity for Uniface applications.

**Related Information**  

[Call-In](Call_in.md "Non-Uniface environments can call in to Uniface components. All communication is passed to the Uniface components, making it possible to create and delete instances of the Uniface components, invoke their operations, and pass data to and from the components")

[Call-Out](Call_out.md "Uniface components can activate non-Uniface components, a process known as call-out.")