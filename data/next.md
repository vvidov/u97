[📋 Table of Contents](../toc.md)

---

# $next

Return the value of the next occurrence of a field. 

$next(Field)

## Parameters

Fieldfield name; can be a literal name, a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. It can optionally contain a qualified field name, for example MYFLD.MYENT. 

## Return Values

  * Value of Field in the next occurrence. 

  * Empty string (""), if there is no next occurrence. 

## Use

Allowed in all Uniface component types.

## Description

The $next function enables you to refer to the contents of a field in the next occurrence. You can use it to: 

  * Copy contents of a field to another field or variable. 

  * Perform calculations. 

  * Make Boolean comparisons. 

However, $next is not always the most efficient way of referring to a field in the next occurrence. This is particularly true when the referenced field is part of an occurrence that has already been active. 

In this case, it is often preferable to store the contents of that field in a variable before moving to the next occurrence, _then_ refer to the variable. This usually costs less processing power. Use the Occurrence Gets Focus trigger to do this. Or, if you are printing, you could also use the Leave Printed Occurrence trigger. 

## Example: Setting a Page Break 

The following example shows the use of the $next function to trigger a page break in a report: 

    ; trigger: Leave Printed Occurrence
    ; entity : INVOICE
    ; if next date different
    ; print totals for date
    ; force page break
    
    if (PAYDATE != $next(PAYDATE))
       printbreak "DAYTOTAL"
       eject
    endif

In this example, the DAYTOTAL break frame is printed and a page break forced after the last occurrence has been printed; if you want something else to happen after printing the last occurrence, you need to be able to test whether the next occurrence exists. Use the compare statement for this. 

![Note icon](../images/note_icon.gif)Note:  The compare statement is usually faster. 

**Related Information**  

compare

$previous