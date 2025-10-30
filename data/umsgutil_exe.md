[📋 Table of Contents](../toc.md)

---

# umsgutil.exe

Command line interface to the Message Utility

umsgutil.exe [/dnp](dnp.md "Register a client application or Uniface Server under a symbolic name with a Uniface Router.")=NetworkPath /dst=Destination /mid=MessageID /msg=MessageData

## Parameters

For the descriptions of the parameters, limits, and possible error messages, see upostmsg.dll.

## Description

The umsgutil.exe executable is the command line interface to the Message Utility. It uses the functionality provided by upostmsg.dll .

The message is sent to the Uniface Router using the same format as the postmessage Proc statement. 

**Related Information**  

[Message API Utility](Message_API_utility1.md "The Message API Utility sends messages to a Uniface application from a non-Uniface application. It exposes the remote postmessage mechanism to non-Uniface applications, so any component, regardless of its implementation or location, can send a remote message to a Uniface component.")