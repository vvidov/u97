[📋 Table of Contents](../toc.md)

---

# WrdActivate

Instruct the WRD to activate the specified operation on a DSP running in the Uniface Server.

$webinfo("SESSIONCOMMANDS"), "WrdActivate", InstanceName.Operation

##  Parameters

InstanceName.Operationoperation on a DSP instance running on the Uniface Server. 

## Description

The WrdActivate command causes the WRD to:

  1. Check whether there is an ID of a session invalidated by the RENEW action and, if so, add the INVALIDATEDSESSION property to the $webinfo SERVERCONTEXT with the value of this invalidated session ID. 

  2. Send request to Uniface Server to activate the targeted DSP operation 

## Example: Activating a Callback Operation 

    putitem/id $webinfo("SESSIONCOMMANDS"), "WrdActivate", "%%$instancename.copySessionContext"