[📋 Table of Contents](../toc.md)

---

# UnifaceComponent.exec

This method call the EXEC trigger.

import com.compuware.uniface.*;

int exec() throws UnifaceException;

## Return Values

Returns $status or, in the event of an error, throws UnifaceException. 

## Description

The exec method in the generated Java, or JavaBean, file calls the Execute trigger in the Uniface component. 

**Related Information**  

[Execute](Execute.md "Location for implementing the Exec operation, which is the default operation for the activate statement.")