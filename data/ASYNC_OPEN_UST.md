[📋 Table of Contents](../toc.md)

---

# $ASYNC_OPEN_UST

Set the path to asynchronous. 

$ASYNC_OPEN_UST=UstName{,...UstName n } 

## Arguments

UstNamename of the asynchronous path. Multiple paths can be specified in a comma-separated list. No spaces are allowed in the path list. 

## Defaults

Assignment file: | client assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

By default, the open statement uses synchronous connection. This assignment setting allows you to specify in the client assignment file which path or paths are asynchronous. The UST name specified must match exactly that specified in the open statement. UST names are case sensitive.