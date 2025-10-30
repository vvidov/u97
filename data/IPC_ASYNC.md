[📋 Table of Contents](../toc.md)

---

# $IPC_ASYNC

Create a thread that listens for interprocess communication (IPC) messages.

$IPC_ASYNC

## Defaults

Assignment file: | application assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

This assignment setting causes a thread to be created at application startup that listens for IPC messages. For each received message, the Asynchronous Interrupt trigger (at application level or component level) is fired and the message is returned in $result.

**Related Information**  

$result

Asynchronous Interrupt (Application)

Asynchronous Interrupt (Component)