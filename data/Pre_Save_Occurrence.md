[📋 Table of Contents](../toc.md)

---

# Pre Save Occurrence

Process an occurrence before it is saved from a component into an XML stream.

Characteristic | Description  
---|---  
Trigger abbreviation| PRSO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  Setting $status has no effect on subsequent trigger processing.   
  
## Trigger Activation

The Pre Save Occurrence trigger is fired immediately before an occurrence is saved from a component into an XML stream. The occurrence is available and can be examined. 

## Description

This trigger tunes the execution of xmlsave. You can use this trigger to customize the process of saving data into an XML stream. For example, an occurrence can be excluded from the save, or the value for a derived field can be calculated. 

## Example: Calculating Values

The following code loops through all the ORDERLINE occurrences an ORDER, to calculate the TOTAL value.

    ;Pre Save Occurrence trigger
    TOTAL.ORDER = 0 ;initialize field value
    forentity "ORDERLINE" ;loop through each ORDERLINE entity
      LINE_TOTAL.ORDERLINE = UNIT_PRICE.ORDERLINE * QUANTITY.ORDERLINE ;calculate the LINE_TOTAL
      TOTAL.ORDER += LINE_TOTAL.ORDERLINE ;calculate the TOTAL
    endfor

**Related Information**  

Uniface XML Stream Processing

[Pre Load Occurrence](Pre_Load_Occurrence.md "Process an occurrence before it is loaded from an XML stream into a component.")

[Post Load Occurrence](Post_Load_Occurrence.md "Process an occurrence after it is loaded from an XML stream into a component.")

[Post Save Occurrence](Post_Save_Occurrence.md "Process an occurrence after it is saved from a component into an XML stream.")