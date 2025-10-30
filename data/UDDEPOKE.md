[📋 Table of Contents](../toc.md)

---

#  uDdePoke

Modifies a data item in a DDE server application that supports its use. It has the following syntax:

in:  |  $50  |  Service name   
---|---|---  
 |  $51  |  Topic name   
 |  $52  |  Item name   
 |  $53  |  Data item   
out:  |  $status  |  0=success, -1=failure   
  
## Description

![Note icon](../images/note_icon.gif)Note: The maximum number of bytes sent by uDdePoke is set by UGETREGC. Currently, this is 7999 bytes.

The Detail trigger of a command button pokes data from fields on the form into Microsoft Excel:

    $50="Excel"
    $51="wrksht.xls"
    $52="R1C1"
    $53=field.entity
    perform "uDdePoke"
    if ($status=0)
    message "Poke succeeded"
    else
    message "Request did not succeed"
    endif