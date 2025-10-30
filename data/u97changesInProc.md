[📋 Table of Contents](../toc.md)

---

# Uniface 9.7: Changes in Proc

New Proc instructions have been added and existing Proc has been enhanced. 

Table 1. New Proc Instructions Proc |  Description |  Introduced in  
---|---|---  
[$callup](callup.md "For the current trigger, call the same trigger one level up in the call-up hierarchy. If the trigger is not defined one level up, then the next available level up is called \(if applicable\).") |  Use the $callup function to call the same trigger at the next level up in the call-up hierarchy , or the next available level up, if applicable. Available only to triggers whose default behavior is to bubble up to the same trigger on a higher object in the hierarchy. |  9.7.03 G302   
  
Table 2. Changed Proc Instructions  Proc  |  Description  |  Introduced in  
---|---|---  
[$occhandle](occhandle.md "Return the handle of the current occurrence of the requested entity.") |  $occhandle can now be used to select an occurrence by setting its $selected attribute. The $selectedoccs attribute and $clearselection operation can be used to get and clear the collection. |  9.7.01  
[$collhandle](collhandle.md "Return the handle of the specified entity.") |  $collhandle can now be used manipulate selected occurrences using the $selectedoccs attribute and $clearselection operation. |  9.7.01  
[$webinfo](webinfo.md "Return or set information about the current web request.") |  $webinfo now has a channel called PATHINPUT that contains a Uniface list of path-based input parameters from a semantic URL. |  9.7.01  

**Related Information**  

[Uniface 9.6: Changes in Proc](u96changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.5: Changes in Proc](u95changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.4: Changes in Proc](u94changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.3: Changes in Proc](u93changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.2: Changes in Proc](u9201changesInProc.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Changes in Proc](ChangesInProc9101.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Deprecated Proc](DeprecatedProc9101.md "Proc instructions that Uniface intends to discontinue are labeled Deprecated. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an obsolete concept or uses old syntax.")