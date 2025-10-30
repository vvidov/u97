[📋 Table of Contents](../toc.md)

---

# forlist /id

Defines a loop that processes all items in an associative list of paired items.

forlist/id ItemId, ItemValue {, Index} in SourceList

Your Proc Code

endfor

## Parameters

  * ItemIdID ($idpart) of the list item 

  * ItemValuevalue ($valuepart) of the list item 

  * Indexitem number ($itemnr); optional

  * SourceListGOLD-separated list to be processed

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The forlist/id statement starts a loop that processes each item in an associative list of id=value pairs. If the SourceList is an indexed list (with no id=value pairs), the ItemId and ItemValue will hold the same value. If the Index is specified, it is also loaded. 

The loop executes the code in the block until one of the following conditions is met:

  * All items in the list have been processes

  * Index > last item number

  * A break statement is encountered

After the loop completes (after the endfor statement), the Index has the value the last item number + 1, or the last item reached before a break statement was encountered.

The Index can be altered by the code in the loop, which enables you to conditionally make changes in the loop as it executes. 

The following example processes a list of strings until it finds "P" in the id part.

     variables
       string vList
       string vItemId
       string vItemValue
       string vIndex
    endvariables
    
    vList = "A=Athens;R=Rome;Sy=Syracuse;P=Pompey;Sp=Sparta"
    
    forlist/id vItemId, vItemValue, vIndex in vList 
        if (vItemId = "P")
           putmess "Loop processing stopped on Item number: %%vIndex, Id: %%vItemId, Value: %%vItemValue"
           break
        endif
        putmess "Processing Item number: %%vIndex, Id: %%vItemId, Value: %%vItemValue"
    endfor

The resulting output looks like this:

     Processing Item number: 1, Id: A, Value: Athens
    Processing Item number: 2, Id: R, Value: Rome
    Processing Item number: 3, Id: Sy, Value: Syracuse
    Loop processing stopped on Item number: 4, Id: P, Value: Pompey

Table 1. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

List Handling in Proc

[Associative Lists](associativeLists.md "Each item in an associative list consists of a pair of associated values separated by an equal sign \(=\), such as a property and its value, or a value and its representation.")

[forlist](forlist.md "Defines a loop that processes all items in an indexed list.")

for

[forentity](forentity.md "Defines a loop that processes all the occurrences of an entity.")