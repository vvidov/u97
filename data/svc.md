[📋 Table of Contents](../toc.md)

---

# /svc

Compile Uniface service components. 

/svc {/inf | /war} {/lis{=2}} {/aft=Datetime} {/bef=Datetime} {/nodebug} {Service} 

## Subswitches

  * /inf

  * /war

  * /lis

  * /aft= or /bef=

  * /nodebug

## Parameters

Servicename of the service to compile; if omitted, all services are compiled (after considering any subswitches). Use wildcard characters to specify multiple services. 

## Use With

idf.exeUniface Development Environment

## Description

The location of compiled services (files with a .svc extension) is determined by the $RSO path. 

By default, /svc displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis subswitches to increase the amount of information displayed. 

Use the /nodebug subswitch to specify that the compiled component(s) cannot be debugged.

Compile all services: 

    /svc *

Compile all services with names ending with VAL: 

    /svc *VAL

Compile the service GENINFO and create a Proc module listing: 

    /svc /lis geninfo

Compile all services _except_ GENINFO, displaying warning messages. Try double quotation marks (") if your system does not allow the wildcard character exclamation point (!). 

    /svc /war "!geninfo"

**Related Information**  

[Services](serviceComponents.md "Service components are designed to handle most Uniface application processing. They usually group together those entities that are needed to support the processing of a business object, such as an order or a customer. For example, an order update service could combine entities used to update both customer and order entities.")