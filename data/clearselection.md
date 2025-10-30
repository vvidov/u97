[📋 Table of Contents](../toc.md)

---

# $clearselection

Built-in entity operation that clears the $selected attribute of all occurrences of the entity.

$collhandle{(Entity)}->$clearselection()

## Description

When an occurrence is selected, its built-in $selected attribute is set to 1 and the occurrence is added to the collection of selected occurrences. This attribute can be addressed using an occurrence handle. For more information, see $occhandle and $selected.

You can use $collhandle->$clearselection to set the $selected attribute to 0 on all occurrences in the selected set..

Version |  Change  
---|---  
9.7.01 |  Introduced  

**Related Information**  

Occurrences

[$clearselection](clearselection.md "Built-in entity operation that clears the $selected attribute of all occurrences of the entity.")