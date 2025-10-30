[📋 Table of Contents](../toc.md)

---

# $ALLOW_FOREIGN_THREADS

Allow Uniface to handle foreign threads.

$ALLOW_FOREIGN_THREADS = True | On | 1

## Defaults

Assignment file: | application files  
---|---  
Section: | [SETTINGS]  
Default value: | N/A  
  
## Description

The assigment setting $ALLOW_FOREIGN_THREADS allows Uniface to handle multiple threads by serializing the invocation of COM objects.

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use $ALLOW_FOREIGN_THREADS unless you have also set Thread Synchronization using Uniface COM Configuration utility. 

**Related Information**  

Configuring the COM Connector

Global Uniface COM Settings