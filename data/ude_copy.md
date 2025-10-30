[📋 Table of Contents](../toc.md)

---

# $ude copy

Copy or convert data from one format to another.

   $ude("copy","misc",Source,Target {,OptionList} )

## Arguments

  * Sourcedatabase path and entity, or an XML file, to be copied or converted, using the following syntax: 

    * Database object: Path:Entity.Model

Either or both of Entity and Model can contain wildcards, for example DEF:ENT*.MOD*.

    * Filenamestring specifying the name of a Uniface XML file, for example myxmlfile.xml

    * ZipArchiveoptional name of a zip archive to contain one or more XML files, for example ziparchive.zip (the full string would be ziparchive.zip:myxmlfile.xml)

When a ZipArchive is specified, it is created in the Zip64 format.

    * Uniface 8 TRX file: trx:Filename

  * Targetdestination database path or an XML file to be converted, using the following syntax: 

    * Database object: Path:

Entity and/or model names following the path are ignored

    * FileNamea target XML file; see FileName, as defined above.

    * ZipArchiveoptional target zip archive; see ZipArchive, as defined above.

  * OptionListassociative list containing one or more options that are appropriate to the operation or the ObjectType. See Option List.

Arguments can also be a field, variable, or function that evaluates to a string or list.

## Return Values

$ude returns the number of records where an attempt was made to process them. This may differ from what is expected. 

Table 1. Values returned by $ude and entitycopy Value |  Description  
---|---  
>=0 |  Success. Number of records where an attempt was made to process them. Detailed information is returned in [$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.").  
<0 |  An error occurred. [$procerror](procerror.md "Return the reason for an error in Proc execution.") contains the exact error and [$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") provides the details.   
8066 |  8066- Copy failed: Open error on input file/table.  This error can occur when no entity descriptors cannot be found.  
  
Errors from -1 through -15 do not stop $ude processing, with the exception of error -9 <UIOSERR_LOGON_ERROR>. The number of ignored errors is returned in $procreturncontext, along with additional information, such as the Uniface release number of the source data, the number of input and output records processed, and messages, warnings, and errors encountered during processing.

## Results

Table 2. Items Returned by $procreturncontext . 

Items are omitted if their value is zero or an empty string.

Item |  Description  
---|---  
Context=Context |  Context of the information. For $ude ("copy"), the value is UDE Copy.   
InputRecords=Number |  Records to be copied.  
OutputRecords=Number |  Records written.   
SkippedRecords=Number |  Records not written due to map file entity mapping to <void>  
WriteErrorsContinues=Number |  Write errors encountered that did not stop the import action.  
InputDescriptors=Number |  Descriptors to be imported. The same descriptor can occur more than once.  
OutputDescriptors=Number |  Signatures actually output. This can be less than the number of InputDescriptors if void mappings are encountered.  
SkippedDescriptors |  Entities mapped to <void>  
InputTrxFiles=Number |  TRX files to copy, if a wildcard was specified.  
InputXmlFiles=Number |  XML files to copy, if a wildcard was specified.  
DETAILS=String |  Messages, warnings, and errors encountered during processing, structured as a list.   
  
## Description

The functionality provided by $ude ("copy") is comparable to that provided by the /cpy command line switch.

If the Source is a database, analyze the application models to be exported. This is required to ensure entity descriptors are generated as .edc files. If entity descriptors are missing, the entity, the copy action will fail with message 8066 - Copy failed: Open error on input file/table Source.

## Option List

The OptionList enables you to influence how the operation works. For example you can specify a map file, or select occurrences that have specific field values when converting data. The OptionList is an associative list containing at least one option and value. Use GOLD ; in specifying multiple options.

Table 3. Options Option |  Description  
---|---  
append=True | False |  Append the objects or data to an existing XML file. The XML file may be located within a zip archive.  
keepopen=True | False |  Keep an XML file open in preparation for appending more data. By default, copy flushes and closes the file each time. However, to improve performance in cases when appending to a file, use this option to keep the file open.  If you set this option to True, you must explicitly flush and close the file using flush or lflush.  
sort=True | False |  Copy the output in primary key order. If this is set to False, depending on the database used, the order in the export file can differ in repeated exports, even if nothing has changed  
map=MapFile | #{Entity|TargetEntity=SourceEntity}  |  Use mapping functionality to determine how data is copied from existing entity and field definitions to new model definitions.  For the following, it is not necessary to specify a MapFile: #use Target Repository definitions to map all entities #Entityuse Target Repository definitions to map the specified entity #TargetEntity=SourceEntityuse Target Repository definitions to map a source entity to a target entity  
tran=TranslationTable  |  Use the specified database translation table for converting the data.  A database translation table is a keyboard translation table that is used to convert character strings during database input or output.   
where=SelectClause  |  Copy selected occurrences. The SelectClause has the following syntax: Field 1Operator ObjectSpec 1{; Field nOperator ObjectSpecn} {"}

  * Fieldname of a field in the source entity. 
  * Operatorlogical operator preceded by GOLD, for example GOLD = ( = ) or GOLD > GOLD = ( >= ).
  * ObjectSpecstring specifying the retrieve profile for objects to be copied. Use the subfield separator GOLD ! GOLD ; ( !; ) to specify multiple conditions.

For more information, see /whr.  
supersede=True | False |  Indicate whether to overwrite existing occurrences having matching primary keys in the target DBMS. 

  * Trueoverwrite occurrences. Default.
  * Falsekeep original data.

printinterval=Number |  Frequency with which a message is displayed, expressed as a number of occurrences.  
commitinterval=Number |  Frequency with which data is stored in the database, expressed as the number of occurrences.  
library=LibraryName |  Specifies the library containing the TranslationTable  is located, if tran is specified.  
  
## Converting Data Using the Map Option

By default, when copying or importing from an XML file, the entity descriptors in the source XML file are used. However, if you specify the map=# option, the entity descriptors in the Repository are used instead. For example, if you want to change the syntax definition of a field to use the W packing code instead of the C packing code, you can export the data, change the syntax definition, then import the data specifying map=# to have it use the new definition. 

## Example: Converting Data

The following instructions convert data via the default path from the default Repository to an XML file and to an XML file in a zip archive.

     $1 = $ude("copy", "misc", "def:myent.mymodel", "myexportfile.xml")
    $2 = $ude("copy", "misc", "def:myent.mymodel", "myzip.zip:myexportfile.xml")

The following instruction converts the contents of an XML file to the database via the default path:

     $1 = $ude("copy", "misc", "myexportfile.xml", "def:")

**Related Information**  

$ude import

$ude export

[$ude compile](ude_compile.md "Compile development objects in the Repository.")

entitycopy

flush

lflush

Syntax of File and Directory Names

Lists and Sublists

Zip Files