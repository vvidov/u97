[📋 Table of Contents](../toc.md)

---

# uDdeAdvise

Registers an automatic link between Uniface and another application.

in:  |  $50 |  Service name   
---|---|---  
 |  $51 |  Topic name   
 |  $52 |  Item name   
 |  $53 |  Link name   
out:  |  $status |  0=success, -1=failure   
  
## Description

The Asynchronous Interrupt trigger is activated on the server side if the data in the specified item changes on the client side (for example, by retrieving a new occurrence in the field), or when the Value Changed trigger is activated on the client side. 

[$result](result.md "Return the result of certain Proc statements and tree widget events.") contains the name of the warm link that fired the Asynchronous Interrupt trigger. $status indicates whether the warm link was established or not.

The Execute trigger is used here to establish the link, and the Asynchronous Interrupt trigger is used to determine what data must be updated:

    trigger _Execute
    $50="Excel"
    $51="wrksht.xls"
    $52="R1C1"
    $53="testlink"
    perform "uDdeAdvise"
    if ($status=0)
       message "Link established"
    else
       message "Link was not established "
    endif

Asynchronous Interrupt trigger

    if ($result="testlink")
    $50="Excel"
    $51="wrksht.xls"
    $52="R1C1"
    perform "uDdeAdvise"
    if ($status=0)
       field.entity=$53
    else
       message "Request did not succeed"
    endif
    endif

**Related Information**  

[DDE Links](DDE_BASICS.md "Applications that communiicate via DDE do so using links that can be defined by copying and pasting them to the destination application or programming them using the DDE syntax rules.")