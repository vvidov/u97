[📋 Table of Contents](../toc.md)

---

# Return Method

Location of values returned by non-Uniface operations at run time. 

Attribute | Value  
---|---  
Physical Property Name| URETVAL  
Property Type| choice  
Value | Representation | Description  
---|---|---  
-1| None|  Returned values are discarded (cast to void), unless there are errors. This is the default value for Java implementations.   
0| In $status|  Return the value of the function to $status. Select a data type for the return value from the drop-down list. The default is Long.   
1| In first parameter|  Return value in the first parameter of the operation. If the operation does not have a first parameter defined as Out, you are warned that it is not possible to specify a return value in the first parameter.   
  
## Description

If you have specified Uniface or stored procedure component implementations, this property is set to In $status and cannot be changed.