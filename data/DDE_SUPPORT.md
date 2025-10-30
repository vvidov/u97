[📋 Table of Contents](../toc.md)

---

# DDE Support

Dynamic Data Exchange (DDE) a communication technology that enables applications running under Microsoft Windows to dynamically exchange data with another via a defined link between them. The communication between such applications is referred to as a _conversation_.

The application that initiates the link, thereby starting the conversion, is called the Client. The application that responds to the client is called the Server. An application can act as the client in some conversions and as the server in others. 

Uniface can act as both a DDE server and client. Uniface provides procedures to request, send, and execute DDE transactions using the perform Proc statement. 

For more information on DDE technology and concepts, see [MDSN](msdn.microsoft.com/library/default.asp?url=/library/en-us/winui/winui/windowsuserinterface/dataexchange/dynamicdataexchange.asp).

**Subtopics**

  * [DDE Links](DDE_BASICS.md)  
Applications that communiicate via DDE do so using links that can be defined by copying and pasting them to the destination application or programming them using the DDE syntax rules.
  * [DDE Syntax Rules](DDE_ADDRESS_SPECIFICATION.md)  

  * Uniface as a DDE Server  
When Uniface acts as a DDE server, the DDE link must be defined in the client application. 
  * Uniface as a DDE Client  
Setting up a Uniface application as a DDE client requires some Proc programming because Uniface does not offer a Paste Link command.
  * Enable DDE Support