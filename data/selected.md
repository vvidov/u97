[📋 Table of Contents](../toc.md)

---

# $selected

Built-in occurrence attribute that indicates whether the occurrence is selected. 

$occhandle {( Entity )}->$selected{= 0 | 1} 

## Use

Allowed in all Uniface component types.

## Description

Individual occurrences may be selected for processing. Each entity occurrence has a built-in Boolean attribute, called $selected, that indicates whether it is selected. 

The user can select occurrences, either singly or using `[Ctrl]`+Click or `[Shift]`+Click to select multiple occurrences. (`[Ctrl]`+`[A]` is not supported.) 

The developer can select (or clear) a single occurrence programmatically by setting the $selected attribute using the occurrence handle. For example:

     variables
      handle hOcc
    endvariables
    hOcc = $occhandle("ENT")  ; A handle to the current occurrence
      ...
      hOcc->$selected = 1     ; Mark the occurrence as selected
      ...
    
      if (hOcc->$selected)    ; Test if the occurrence is selected
        ...
      endif
    
      hocc->$selected = 0     ; Clear the selection

When an occurrence is selected, it is added to the collection of selected occurrences. You can use $collhandle->$selectedoccs to address this set, and $collhandle->$clearselection to clear the selection for all occurrences in the set.

Version |  Change  
---|---  
9.7.01 |  Introduced  

**Related Information**  

Occurrences

[$collhandle](collhandle.md "Return the handle of the specified entity.")