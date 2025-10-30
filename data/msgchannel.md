[📋 Table of Contents](../toc.md)

---

# Output Channel

Specifies the information stream to be directed to the output box.

MsgChannel=" 1 | 2 | 3"

Attribute |  Value  
---|---  
Physical Property Name| MsgChannel  
Property Type| number  
Dynamic?| Yes  
Default value| (default)  
Value |  Representation |  Description  
---|---|---  
1| Compiler |  Messages issued by the compiler when compiling a component or analyzing a model.  
2| Putmess|  Messages issued by the putmess Proc statement.  
3| Message|  Messages issued by the message Proc statement.  
 | (default)|  Use the channel specified for the widget in the .ini file.  
  
## Description

Regardless of the setting, the output is also directed to the message frame, to ensure compatibility with previous versions of Uniface.

## Applies To

Output Box