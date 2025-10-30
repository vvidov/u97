[📋 Table of Contents](../toc.md)

---

# PROCESSINGINST

Operation activated by the SAX parser when a processing instruction is encountered.

operation PROCESSINGINST 

params 

   string Target: in 

   string Data: in 

endparams 

Implement your code here

end; PROCESSINGINST operation

## Parameters

  * Target

  * Data

## Description

Processing instructions specify application-specific data, similar to #pragma for C compilers. 

A processing instruction has the format <?target data?/>. The target is returned in the parameter Target, the rest up to the closing ?/> is returned in parameter Data.