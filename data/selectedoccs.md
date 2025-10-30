[📋 Table of Contents](../toc.md)

---

# $selectedoccs

Built-in entity attribute that contains a Struct of handles to occurrences that have been selected. 

$collhandle{(Entity)}->$selectedoccs

## Description

When an occurrence is selected, its built-in $selected attribute is set to 1 and the occurrence is added to the collection of selected occurrences. This attribute can be addressed using an occurrence handle. For more information, see [$occhandle](occhandle.md "Return the handle of the current occurrence of the requested entity.") and $selected.

You can use $collhandle->$selectedoccs to address the set of selected occurrences.

Version |  Change  
---|---  
9.7.01 |  Introduced  

**Related Information**  

Occurrences

[$clearselection](clearselection.md "Built-in entity operation that clears the $selected attribute of all occurrences of the entity.")