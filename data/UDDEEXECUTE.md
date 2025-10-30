[📋 Table of Contents](../toc.md)

---

# uDdeExecute

Sends a command string to a DDE server application. 

in:  |  $50  |  Service name   
---|---|---  
 |  $51  |  Topic name   
 |  $53  |  Command string   
out:  |  $status  |  0=success, -1=failure   
  
## Description

The syntax and semantics of the command string depend on the server application.

![Note icon](../images/note_icon.gif)Note: The maximum number of bytes sent by uDdeExecute is set by UGETREGC. Currently, this is 7999 bytes.

uDdeExecute is used to open a worksheet in Microsoft Excel, move the focus to a certain cell and paste the contents of a Uniface field into that cell:

    $50="Excel"
    $51="system"
    $53="[Open(%%"c:\wrksht.xls%%")][Select(%%"R4C5%%")][Formula(%%"%%field%%%%%")]"
    perform "uDdeExecute"
    if ($status=0)
    message "Execute succeeded"
    else
    message "Execute did not succeed"
    endif