[📋 Table of Contents](../toc.md)

---

# Act on Each Click

Determine how Uniface handles double-clicking a command button. 

Attribute |  Value  
---|---  
Physical Property Name| ActOnEachClick  
Property Type| uboolean  
Dynamic?| No  
Default value| True  
  
## Values

Value |  Description  
---|---  
True |  Each time the user clicks the command button while Uniface is busy, the Detail trigger action is added to the queue for execution.  
False |  Clicking on a command button while Uniface is busy has no effect.  
  
## Description

To set this property for all command buttons, edit the usys.ini file. By default, it is true (on):

     CommandButton=ucmdbutton(tooltip=on;font=buttonfont;ActOnEachClick=on)

## Applies To

Command Button