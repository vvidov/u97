[📋 Table of Contents](../toc.md)

---

# Uniface as a DDE Client

Setting up a Uniface application as a DDE client requires some Proc programming because Uniface does not offer a Paste Link command.

The client can request data from the server ("request"), send updated data to the server ("poke"), and send commands to the server ("execute"). All DDE transactions require the client to specify an address, consisting of the following strings:

  * Serviceidentifies the DDE server application

  * Topicoften identifies a document, a worksheet, or a Uniface component

  * Itemidentifies exactly which part of the topic is requested, for example, a cell in Microsoft Excel, a bookmark in Microsoft Word, or a field in Uniface.

Uniface provides the following procedures to request, send, and execute DDE transactions using the perform Proc statement:

  * uDdeRequestgets data from the server application

  * uDdePokeputs data into the server application

  * uDdeExecuteexecutes commands in the server application

  * uDdeAdviseestablishes an automatic link (warm link)

  * uDdeUnadvisecancels a warm link

The procedures uDdeRequest, uDdeAdvise, uDdePoke, and uDdeExecute normally have a time-out of one second. They will return failure ($status is -1) if the DDE transaction is not completed within that time. For some applications, this time-out is too short. To adjust the time-out value, set the TimeOut value in the .ini file.

**Subtopics**

  * [DDE Conversation Management](DDE_CONV_MANAGE.md)  
The 3GL functions uDdeStartConv() and uDdeStopConv() are available for managing a conversation in a DDE exchange.
  * [uDdeAdvise](UDDEADVISE.md)  
Registers an automatic link between Uniface and another application.
  * [uDdeExecute](UDDEEXECUTE.md)  
Sends a command string to a DDE server application. 
  * [uDdePoke](UDDEPOKE.md)  
Modifies a data item in a DDE server application that supports its use. It has the following syntax:
  * [uDdeRequest](UDDEREQUEST.md)  
Requests a data item from a DDE server application. 
  * [uDdeUnadvise](UDDEUNADVISE.md)  
Cancels an automatic link.

**Related Information**  

[DDE Links](DDE_BASICS.md "Applications that communiicate via DDE do so using links that can be defined by copying and pasting them to the destination application or programming them using the DDE syntax rules.")