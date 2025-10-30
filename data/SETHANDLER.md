[📋 Table of Contents](../toc.md)

---

# SETHANDLER

Specifies the component instance to serve as the SAX handler. 

SETHANDLER(Instance)

## Parameters

Parameter | Data Type | Direction | Description  
---|---|---|---  
Instance | String | IN | Name of the component instance that handles SAX callback operations.  
  
## Return Values

Number | Error | Description  
---|---|---  
59 | <UACTERR_NO_OPERATION> | No callback operation can be found.  
  
## Description

This operation must be activated prior to calling PARSE or PARSEFILE. 

A valid handler component must implement at least one of the supported callback operations. Otherwise, SETHANDLER returns an error 

    activate $50.setHandler($instancename)

This will set the current component instance as the SAX handler instance.