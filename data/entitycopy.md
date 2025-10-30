[📋 Table of Contents](../toc.md)

---

# entitycopy

Copy data from one DBMS or file to another. 

entitycopy Source, Target {, Options}

## Parameters

  * Sourcedatabase path and entity, or an XML file, to be copied, using the following syntax: 

    * Database object: Path:Entity.Model

Either of both of Entity and Model can contain wildcards, for example DEF:ENT*.MOD*

    * XML file:  xml:{ZipArchive:}Filename

For example, xml:myxmlfile.xml or xml:ziparchive.zip:myxmlfile.xml

When a ZipArchive is specified, it is created in the Zip64 format.

    * Uniface 8 TRX file: trx:Filename

  * Targetdestination database path or XML file using the following syntax: 

    * Database objects: Path:

Entity and/or model names following the path are ignored.

    * XML filesame syntax as above

  * List of one or more options that influence how the data is copied. See Options.

## Return Values

Table 1. Values returned by $ude and entitycopy Value |  Description  
---|---  
>=0 |  Success. Number of records where an attempt was made to process them. Detailed information is returned in [$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.").  
<0 |  An error occurred. [$procerror](procerror.md "Return the reason for an error in Proc execution.") contains the exact error and [$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") provides the details.   
8066 |  8066- Copy failed: Open error on input file/table.  This error can occur when no entity descriptors cannot be found.  
  
Table 2. Values commonly returned by $procerror Value  |  Error constant  |  Meaning   
---|---|---  
-1 through -25 |  Various. See $procerror |  Database I/O and network communication errors.  
-1107 |  <UPROCERR_PATH> |  The path name is not correct or the path does not exist, for example, no assignment is found for the path.   
  
Errors from -1 through -15 do not stop the entitycopy process, with the exception of error -9 <UIOSERR_LOGON_ERROR>. The number of ignored errors is returned in $procreturncontext, along with additional information, such as the Uniface release number of the Source, and the number of input and output records processed.

Table 3. Items Returned by $procreturncontext after entitycopy. 

Items are omitted if their value is zero or an empty string.

Item |  Description  
---|---  
Context=Context |  Previously executed command that set the value of $ProcReturnContext: EntityCopy  
Error=Number |  Error number if process failed on error  
InputRecords=Number |  Records to be copied.  
OutputRecords=Number |  Records written.   
SkippedRecords=Number |  Records not written due to map file entity mapping to <void>  
WriteErrorsContinues=Number |  Write errors encountered that did not stop the copy action.  
InputDescriptors=Number |  Descriptors to be copied. The same descriptor can occur more than once.  
OutputDescriptors=Number |  Signatures actually output. This can be less than the number of InputDescriptors if void mappings are encountered.  
SkippedDescriptors=Number |  Entities mapped to <void>  
InputTrxFiles=Number |  TRX files to copy, if a wildcard was specified.  
InputXmlFiles=Number |  XML files to copy, if a wildcard was specified.  
Release=ReleaseNumber |  Number of the Uniface release of the source data.  
DETAILS=String |  Detailed information about messages, warnings, and errors encountered during processing, structured as a list.   
  
## Use

Allowed in all Uniface component types.

## Description

The entitycopy Proc statement copies or converts one or more entity occurrences from a source database or file to another. It enables you to incorporate the functionality provided by the /cpy command line switch into your Uniface application.

entitycopy is typically used to export and import user data, but it can also be used to convert data, with or without a map file. By default, when copying or importing from an XML file, the entity descriptors in the source XML file are used. However, if you specify the map=# option, the entity descriptors in the Repository are used instead. For example, if you want to change the syntax definition of a field to use the W packing code instead of the C packing code, you can export the data, change the syntax definition, then import the data specifying map=# to have it use the new definition. 

If the Source is a database, analyze the application models to be exported. 

The copy process does not consider referential integrity constraints. It is assumed that the data to be copied is complete and correct. 

## Options

The Options enables you to influence how the data is copied. For example, you can specify a map file, or select occurrences that have specific field values. 

The Options is an associative list containing at least one option and value, using GOLD ; ( ; )as a separator.

Table 4. Options Option |  Description  
---|---  
append=TRUE | FALSE |  Append the data to an existing XML file  
keepopen=TRUE | FALSE |  Keep an XML file open in preparation for appending more data. Only applicable if Target is a single file. By default, if the Target is an XML file, the file is flushed and closed each time the entitycopy command is used. However, to improve performance in cases when appending to a file, use this option to keep the file open.   
sort=True | False |  Copy the output in primary key order. If this is set to False, depending on the database used, the order in the export file can differ in repeated exports, even if nothing has changed  
map=MapFile | #{Entity|TargetEntity=SourceEntity}  |  Use mapping functionality to determine how data is copied from existing entity and field definitions to new model definitions.  For the following, it is not necessary to specify a MapFile: #use Target Repository definitions to map all entities #Entityuse Target Repository definitions to map the specified entity #TargetEntity=SourceEntityuse Target Repository definitions to map a source entity to a destination entity  
tran=TranslationTable  |  Use the specified database translation table for converting the data.  A database translation table is a keyboard translation table that is used to convert character strings during database input or output.   
library=TranslationTableLibrary  |  Library in which the TranslationTable  is located.  
where=SelectClause  |  Copy selected occurrences. The SelectClause has the following syntax: Field 1Operator ObjectSpec 1{; Field nOperator ObjectSpecn} {"}

  * Fieldname of a field in the source entity. 
  * Operatorlogical operator preceded by GOLD, for example GOLD = ( = ) or GOLD > GOLD = ( >= ).
  * ObjectSpecstring specifying the retrieve profile for objects to be copied. Use the subfield separator GOLD ! GOLD ; ( !; ) to specify multiple conditions.

For information on specifying repository objects, see /whr.  
supersede=TRUE | FALSE |  Indicate whether to overwrite existing occurrences having matching primary keys in the target DBMS.  
printinterval=Number |  Frequency with which a message is displayed, expressed as a number of occurrences.  
commitinterval=Number |  Frequency with which data is stored in the database, expressed as the number of occurrences.  
  
## Example: Exporting and Importing Data

The following examples show how entitycopy can be used to export and import data.

     ;export data
    entitycopy "def:myent.mymodel", "xml:myexportfile.xml"
    entitycopy "def:myent.mymodel", "xml:myzip.zip:myexportfile.xml"
    
    ;import data
    entitycopy "xml:myexportfile.xml", "def:myent.mymodel"

## Error Handling

entitycopy is a batch processing instruction, so it is possible for errors to occur either in executing entitycopy itself, or while processing an operation that it invokes. For example, if you specify a source file that does not exist, $status returns -4 and $procreturncontext  returns:

     Context=EntityCopy;
    Release=9.5;
    DETAILS=
     DETAILS=
      ID=8026!!!;MESSAGE=8026 - Input file mycart.xml does not exist.!!;
      ID=8080!!!;MESSAGE=8080 - Nothing copied.

However, if you use entitycopy to import a file and it $status contains 0, this indicates the entitycopy executed successfully, but no records were actually imported. $procreturncontext contains more information.

For example, after importing an a data field, $status contains 0 and $procreturncontext returns the following (formatted for readability):

     Context=EntityCopy;
    InputRecords=9;
    WriteErrorsContinued=9;
    InputDescriptors=5;
    InputXmlFiles=1;
    Release=9.5;
    DETAILS=
      Operation=entitycopy!!;
        From=mycars.xml!!;
        To=!!;
        InputRecords=0!!;
        OutputRecords=0!!;
        DETAILS=!;
      Operation=entitycopy!!;
        From=mycars.xml!!;
        To=!!;
        InputRecords=1!!;
        OutputRecords=0!!;
        DETAILS=
          ID=8069!!!!;
          MESSAGE=8069 - Copy failed: Write error on file/table 'DEF:UCSCH.DICT'.!;
      Operation=entitycopy!!;
        From=mycars.xml!!;
        To=!!;
        InputRecords=0!!;
        OutputRecords=0!!;
        DETAILS=
          ID=8078!!!!;
          MESSAGE=8078 - Copy from 'mycars.xml' to 'DEF:UCSCH.DICT'.!;
      Operation=entitycopy!!;
        From=mycars.xml!!;
        To=!!;
        InputRecords=0!!;
        OutputRecords=0!!;
        DETAILS=
          ID=8074!!!!;
          MESSAGE=8074 - Copied from 'mycars.xml' to 'DEF:UCSCH.DICT' total records/rows 0.!;
      Operation=entitycopy!!;
        From=mycars.xml!!;
        To=!!;
        InputRecords=1!!;
        OutputRecords=0!!;
        DETAILS=
          ID=8069!!!!;
          MESSAGE=8069 - Copy failed: Write error on file/table 'DEF:UCTABLE.DICT'.!;
    ...

$procreturncontext indicates that 9 non-fatal write errors were encountered (WriteErrorsContinued=9) and the DETAILS topic provides additional information for each error. For actual I/O error messages, you need to check the message frame or log files.

## Example: Specifying Multiple Conditions with where=

The following example uses the where= option to retrieve all entities where the organization name (field ORGNAME) starts with letters A through C, and the city (field CITY) is Detroit. The use of the GOLD subfield separator (!;) in the where option implies a logical AND. The GOLD separators and operators are underlined.

     entitycopy "def:ORG.ORGSMODEL", "xml:ABCOrgs.xml", %\
    "printinterval=50 ;where=ORGNAME >=A&<=D!;CITY=Detroit"

## Example: Specifying Alternative Conditions with where=

The following example uses the where= option to retrieve all entities where the product code (field CODE) starts with letters A through C, or the product category (field CATEGORY) is footwear. To specify a logical OR between subfields in the where option, place the OR operator (GOLD |) immediately after the subfield operator. 

     entityCopy "def:PRODUCT.PRODUCTS", "xml:myexportfile.xml", %\
    "printinterval=50 ;where=CODE >=A &<=D !;CATEGORY|=footwear"

Table 5. History Version |  Change  
---|---  
9.1.01 |  Introduced  
9.5.01 |  Removed the option prcadditional=true. The information it requested is now returned in DETAILS section of $procreturncontext.   

**Related Information**  

Data Export, Import, and Conversion

Zip Files

[/cpy](cpy.md "Copy data from one DBMS to another.")

[$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.")