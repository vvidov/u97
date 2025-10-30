[📋 Table of Contents](../toc.md)

---

# $nmforms

Return a list of all non-modal form instances in the component pool. 

$nmforms

## Return Values

  * String containing a list of form instance names. (This list can be manipulated with Proc statements such as getitem, getlistitems, and so on.) 

  * Empty string (""), if no non-modal forms have been started. 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Example: Listing Active Non-Modal Forms 

The following example could be used to fill the field LISTBOX with the list of non-modal forms that are currently active: 

    $valrep(LISTBOX) = $nmforms

To allow the user to change focus to the desired form, the Detail trigger for LISTBOX contains the following code: 

    ; trigger: Detail for LISTBOX
    
    if (LISTBOX != " ")
       setformfocus LISTBOX
    endif

**Related Information**  

newinstance