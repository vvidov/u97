[📋 Table of Contents](../toc.md)

---

# Message API Utility

The Message API Utility sends messages to a Uniface application from a non-Uniface application. It exposes the remote postmessage mechanism to non-Uniface applications, so any component, regardless of its implementation or location, can send a remote message to a Uniface component.

The utility activates an internal Uniface component (UMSGUTIL), which sends an asynchronous message to the component instance specified. The message is placed in the event queue of the receiving application, from where it is delivered to the Asynchronous Interrupt trigger of the specified component instance. 

The utility can be accessed in several ways:

  * Command line interface umsgutil.exe. 

  * ActiveX component unimsg.ocx, which acts as a wrapper for the Message API Utility. 

  * DLL upostmsg.dll, which implements the UPostMessage function. Applications can call this API directly. 

**Subtopics**

  * umsgutil.exe  
Command line interface to the Message Utility
  * upostmsg.dll  
Implementation of the Message Utility. Applications can call this API directly. 
  * [Install ActiveX Component](Install_ActiveX_component.md)