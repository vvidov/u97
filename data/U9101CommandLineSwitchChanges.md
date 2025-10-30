[📋 Table of Contents](../toc.md)

---

# Uniface 9.1: Changes in Command Line Switches

Changes have been made to the functionality of some command line switches and subswitches

Table 1. New Command Line Switches and SubswitchesSwitch | Description  
---|---  
[/noc](noc.md "Compile and save components to disk without compressing them.") | Compiles and saves components to disk as uncompressed files.   
  
Table 2. Changed Command Line Switches and SubswitchesSwitch | Change  
---|---  
[/cpy](cpy.md "Copy data from one DBMS to another.") | Supports ZIP archives No longer allows /cut switch  
[/imp](imp.md "Import an application export file.") | Supports ZIP archives  
  
Table 3. Deprecated and Deleted Switches Switch | Change | Reason for Change  
---|---|---  
/cro | Deleted  | Cross-reference facility is no longer available.  
/cut subswitch (with /cpy)  | Deleted  | TRX is no longer a supported export file format  
/pre switch | Deleted | Application distribution using distribution lists is no longer available   
/exp switch | Deleted | Application distribution using distribution lists is no longer available   
/zip switch | Deleted | Components are now compressed by default, so this switch is no longer required.   

**Related Information**  

Uniface 9.3: Changes in Command Line Switches

Uniface 9.2: Changes in Command Line Switches