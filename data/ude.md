[📋 Table of Contents](../toc.md)

---

# $ude

Perform actions on Repository data, including compiling, exporting, importing, and converting. 

$ude (Operation, Argument1, Argument2, Argument3 {, OptionList} )

## Arguments

  * Operationaction to perform; one of: 

    * "compile"see $ude compile

    * "copy"see $ude copy

    * "delete"see $ude delete

    * "exist"see $ude exist

    * "export"see $ude export

    * "getReferenceList"see $ude getReferenceList

    * "import" "misc"see $ude import

    * "import" "symboltable"see $ude import symboltable

    * "load"see $ude load

  * Argument1-3operation-specific arguments. 

  * OptionListassociative list containing one or more options that are appropriate to the Operation

## Return Values

Table 1. Values returned by $ude and entitycopy Value |  Description  
---|---  
>=0 |  Success. Number of records where an attempt was made to process them. Detailed information is returned in [$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.").  
<0 |  An error occurred. [$procerror](procerror.md "Return the reason for an error in Proc execution.") contains the exact error and [$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") provides the details.   
8066 |  8066- Copy failed: Open error on input file/table.  This error can occur when no entity descriptors cannot be found.  
  
Table 2. Possible Values of $procerror Returned Following $ude Value |  Error Constant |  Meaning  
---|---|---  
-1 through -25 |  Various |  Database I/O and network communication errors. For more information, see [$procerror](procerror.md "Return the reason for an error in Proc execution.").  
-9 |  UIOSERR_LOGON_ERROR |  DBMS logon error; for example, the maximum number of DBMS logons has already been reached.   
-1700 |  UDEERR_UDE_NOT_AVAILABLE |  Function is not available at runtime  
-1701  |  UDEERR_OPERATION  |  Invalid operation name Occurs when the first argument of the $ude function is incorrect.   
-1702  |  UDEERR_OPERATION_NOT_ALLOWED  |  Operation not allowed in combination with Object Occurs when the first argument of the $ude function is incorrect.   
-1703  |  UDEERR_OBJECTTYPE  |  Invalid ObjectType Occurs when the second argument of the $ude function is incorrect.   
-1704  |  UDEERR_OBJECTTYPE_NOT_ALLOWED  |  ObjectType is not supported Occurs when the second argument of the $ude function is incorrect.   
-1706  |  UDEERR_COMPILE  |  Failed to compile  
-1715  |  UDEERR_TEMPLATE  |  Failed to find @Template  
-1717  |  UDEERR_OPERAND  |  Invalid operand  
-1718  |  UDEERR_COPY  |  Invalid copy / import / export Occurs when the copy, import, or export operation failed.   
-1720  |  UDEERR_GENERAL  |  Failed to process  
  
Errors from -1 through -15 do not stop copy, import, or export processing, with the exception of error -9 <UIOSERR_LOGON_ERROR>.

Table 3. Items Returned by $procreturncontext after $ude Item |  Description |  UDE Copy |  UDE Import |  UDE Export |  UDE Compile  
---|---|---|---|---|---  
Context=Context |  Context of the information. Can have the value EntityCopy, UDE Copy, UDE Import, UDE Export, or UDE Compile.  |  X |  X |  X |  X  
InputRecords=Number |  Records to be copied, exported, or imported. |  X |  X |  X |    
OutputRecords=Number |  Records actually written.  |  X |  X |  X |    
SkippedRecords=Number |  Records not written due to map file entity mapping to <void> |  X |  X |  X |    
WriteErrorsContinues=Number |  Write errors encountered that did not stop the copy action. |  X |  X |  X |    
InputDescriptors=Number |  Descriptors to be copied, exported, or imported. The same descriptor can occur more than once. |  X |  X |  X |    
OutputDescriptors=Number |  Signatures actually written. This can be less than the number of InputDescriptors if void mappings are encountered. |  X |  X |  X |    
SkippedDescriptors |  Entities mapped to <void> |  X |  X |  X |    
InputTrxFiles=Number |  TRX files to copy, if a wildcard was specified. |  X |  X |  |    
InputXmlFiles=Number |  XML files to copy, if a wildcard was specified. |  X |  X |  |    
InputSignatures=Number |  Signatures found for compilation  |  |  |  |  X  
OutputSignatures=Number |  Signatures compiled  |  |  |  |  X  
InputComponents=Number |  Components found for compilation  |  |  |  |  X  
OutputComponents=Number |  Components compiled  |  |  |  |  X  
InputApplications=Number |  Applications found for compilation  |  |  |  |  X  
OutputApplications=Number |  Applications compiled  |  |  |  |  X  
InputModels=Number |  Models found for compilation  |  |  |  |  X  
OutputModels=Number |  Models compiled  |  |  |  |  X  
InputDescriptors=Number |  Entities found for compilation  |  |  |  |  X  
OutputDescriptors=Number |  Entities compiled  |  |  |  |  X  
InputLibraryItems =Number |  Library items found for compilation, such as menus, glyphs, global Proc  |  |  |  |  X  
OutputLibraryItems=Number |  Library items compiled  |  |  |  |  X  
Infos=Number |  Number of information messages generated during compilation  |  |  |  |  X  
Warnings=Number |  Number of warning messages generated during compilation  |  |  |  |  X  
Errors=Number |  Number of error messages generated during compilation |  |  |  |  X  
Release=ReleaseNumber |  Uniface release of the source data. |  X |  X |  X |  X  
DETAILS=String |  Messages, warnings, and errors encountered during processing, structured as a list.  |  X |  X |  X |  X  
  
## Use

$ude requires a fully configured Repository to be available.

Allowed in form, report, and server page components (and in service components that are not self-contained) 

## Description

The $ude function enables you to create components that support your own development processes, for example, in automating exports and backups, managing sources, compiling and building applications, and so on. 

![Note icon](../images/note_icon.gif)Note: The $ude function can only be used in the Development Environment (idf.exe) on Windows.

## Processing Information and Error Handling

$ude is usually used as a batch processing function, so it is possible for errors to occur either in executing $ude itself, or while processing an operation that it invokes. For example, if you specify an import file that does not exist, $ude itself returns an error -1718.

However, if $ude returns 0, this indicates the $ude executed successfully, but does not indicate that the operation itself succeeded. For example, the following instructions could all result in 0 being returned, but the reasons may vary:

  * $return$ = $ude("import", "misc", "myexport.xml","","supersede=false,"")

Returns 0 if the contents of myexport.xml are already in the Repository.

  * $return$ = $ude("export", "component", "myf*","")

Returns 0 if no components matched the profile.

  * $return$ = $ude("compile", "form", "my*","")

Returns 0 if the forms matching the profile were compiled, but also if no forms were compiled.

To get more detail about the actual processing, examine the information returned in $procreturncontext. 

For example, if $ude("compile") successfully compiled the forms, $procreturncontext returns the following (formatted for readablity): 

     Context=UDE compile;
    InputComponents=2;
    OutputComponents=1;
    Infos=32;
    Warnings=2;
    Errors=1;
    Details=
     ID=1016!!;
      MESSAGE=(Fields for) entity DEBUG not found in application model, generating now...!!;
      SEVERITY=Warning!;
     ID=1301!!;
      MESSAGE=Component variable "LNR" is not referenced in the component.!!;
      SEVERITY=Info!;

However, if $ude("compile") executed successfully but no forms were compiled, $procreturncontext returns the following: 

     Context=UDE Compile

This could be because no forms matched the profile.

Table 4. History Version |  Change  
---|---  
9.1.01 |  Introduced  
9.3.01 |  Added actions: "delete", "exist", "load", "getreferencelist", and "import" "symboltable"  
9.5.01 |  The option prcadditional=true no longer has any effect.   
  
**Subtopics**

  * $ude compile  
Compile development objects in the Repository. 
  * $ude copy  
Copy or convert data from one format to another.
  * $ude delete  
Delete a symbol table or Proc listing, or a runtime object on the $RSO path.
  * $ude exist  
Check whether a runtime object, symbol table, or Proc listing exists.
  * $ude export  
Export data from the Repository. 
  * $ude getReferenceList  
Retrieve a list of all runtime objects referenced by a specified object. 
  * $ude import  
Import data into the Repository
  * $ude import symboltable  
Import symbol table files into the UXCROSS repository table
  * $ude load  
Load a symbol table or Proc listing from a file into a field or variable.

**Related Information**  

/cpy

Data Export, Import, and Conversion

[$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.")

[$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.")