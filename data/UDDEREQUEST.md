[📋 Table of Contents](../toc.md)

---

# uDdeRequest

Requests a data item from a DDE server application. 

in:  |  $50  |  Service name   
---|---|---  
 |  $51  |  Topic name   
 |  $52  |  Item name   
out:  |  $53  |  Data item   
 |  $status  |  0=success, -1=failure   
  
## Description

When uDdeRequest is used to return data from a cell in a Microsoft Excel application, the contents of the cell is appended with a carriage return character. Consider this when you are querying the length of returned data.

The Detail trigger of a command button uses uDdeRequest to retrieve data from Microsoft Excel and place it in a field:

    $50="Excel"
    $51="wrksht.xls"
    $52="R2C2"
    perform "uDdeRequest"
    if ($status=0)
    field.entity=$53
    else
    message "Request did not succeed"
    endif