[📋 Table of Contents](../toc.md)

---

# for

Define a counter-based processing loop.

for Counter = StartValue to EndValue {step StepValue}

Your Proc Code

endfor

## Parameters

  * Countercurrent value of the counter

  * StartValueinitial value of the counter

  * EndValueend value of the counter

  * StepValuestep size by which the counter is incremented (or decremented); if not specified, the default value is 1.

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The for statement defines a counter-based processing loop, which initializes Counter with the StartValue and repeatedly executes the code in the block until one of the following conditions is met:

  * StepValue >= 0 and Counter > EndValue

  * StepValue < 0 and Counter < EndValue

  * A break statement is encountered

After the loop completes (after the endfor statement), the Counter holds the value it had when the loop ended. 

The Counter, EndValue and StepValue can be altered by the code in the loop, which enables you to conditionally make changes in the loop as it executes. 

![Note icon](../images/note_icon.gif)Note: If the EndValue is not specified, the loop runs forever, so it must be broken by a break.

In the following example, the counter (vCounter) is decreased by 2 each time the for loop is executed. A break statement stops the loop after it has executed 6 times.

     variables
       numeric vCounter
       numeric vLoops
    endvariables
    
    vLoops = 0
    for vCounter = 100 to 0 step -2
    	vLoops += 1	
        putmess "Counter: %%vCounter, Loop count: %%vLoops "
        if (vLoops >= 6) 
    	   putmess "Loop processing stopped" 
           break
        endif
    endfor

The resulting output looks like this:

     Counter: 100, Loop count: 1
    Counter: 98, Loop count: 2
    Counter: 96, Loop count: 3
    Counter: 94, Loop count: 4
    Counter: 92, Loop count: 5
    Counter: 90, Loop count: 6
    Loop processing stopped

## Example: Calculating Values

The following code loops through all the ORDERLINE occurrences an ORDER, to calculate the TOTAL value.

    ;Pre Save Occurrence trigger
    TOTAL.ORDER = 0 ;initialize field value
    forentity "ORDERLINE" ;loop through each ORDERLINE entity
      LINE_TOTAL.ORDERLINE = UNIT_PRICE.ORDERLINE * QUANTITY.ORDERLINE ;calculate the LINE_TOTAL
      TOTAL.ORDER += LINE_TOTAL.ORDERLINE ;calculate the TOTAL
    endfor

Table 1. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

[forentity](forentity.md "Defines a loop that processes all the occurrences of an entity.")

[forlist](forlist.md "Defines a loop that processes all items in an indexed list.")

[forlist /id](forlist_id.md "Defines a loop that processes all items in an associative list of paired items.")