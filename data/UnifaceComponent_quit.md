[📋 Table of Contents](../toc.md)

---

# UnifaceComponent.quit

This method calls the Quit trigger.

import com.compuware.uniface.*;

int quit() throws UnifaceException;

## Return Values

Returns $status. In the event of an error, it throws UnifaceException. 

## Description

The quit method in the generated Java, or JavaBean, file calls the predefined Quit trigger in the Uniface component. 

**Related Information**  

[Quit](Quit.md "Location for handling processing that should occur during a Quit request.")