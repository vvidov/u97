[📋 Table of Contents](../toc.md)

---

# $ude import

Import data into the Repository

$ude("import", "misc",  {ZipArchive:}Filename {,"",OptionsList} )

## Arguments

  * ZipArchiveoptional name of a zip archive to contain one or more XML files, for example ziparchive.zip (the full string would be ziparchive.zip:myxmlfile.xml)

  * Filenamestring specifying the name of a Uniface XML file, for example myxmlfile.xml

  * OptionsListassociative list containing one or more import options.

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
Context=Context |  Context of the information. For $ude("import"), the value is UDE Import.   
Error=Number |  Error number if process failed on error  
InputRecords=Number |  Records to be imported.  
OutputRecords=Number |  Records imported.   
SkippedRecords=Number |  Records not imported due to map file entity mapping to <void>  
WriteErrorsContinues=Number |  Write errors encountered that did not stop the import action.  
InputDescriptors=Number |  Descriptors to be imported. The same descriptor can occur more than once.  
OutputDescriptors=Number |  Signatures actually imported. This can be less than the number of InputDescriptors if void mappings are encountered.  
SkippedDescriptors |  Entities mapped to <void>  
InputTrxFiles=Number |  TRX files to copy, if a wildcard was specified.  
InputXmlFiles=Number |  XML files to copy, if a wildcard was specified.  
DETAILS=String |  Messages, warnings, and errors encountered during processing, structured as a list.   
  
## Description

The $ude ("import") function enables you to create components that support your own development processes. It is not intended for use in applications in the runtime environment, for example to import application data. For this purpose, you can use entitycopy.

When used with the misc keyword, the functionality provided by $ude ("import") is comparable to that provided by the /imp command line switch.

## Options List

The OptionsList enables you to influence how the operation works. For example you can specify that the import action use a map file. The OptionsList is an associative list containing at least one option and value. Use GOLD ; in specifying multiple options.

Table 3. Import Options Option |  Description  
---|---  
map=MapFile | #{Entity|TargetEntity=SourceEntity}  |  Use mapping functionality to determine how data is imported from existing entity and field definitions to new model definitions.  For the following, it is not necessary to specify a MapFile: #use Target Repository definitions to map all entities #Entityuse Target Repository definitions to map the specified entity #TargetEntity=SourceEntityuse Target Repository definitions to map a source entity to a target entity  
tran=TranslationTable  |  Use the specified database translation table for converting the data.  A database translation table is a keyboard translation table that is used to convert character strings during database input or output.   
supersede=True | False |  Indicate whether to overwrite existing occurrences having matching primary keys in the target DBMS. 

  * Trueoverwrite occurrences. Default.
  * Falsekeep original data.

printinterval=Number |  Frequency with which a message is displayed, expressed as a number of occurrences  
commitinterval=Number |  Frequency with which data is stored in the database, expressed as the number of occurrences  
library=LibraryName |  Specifies the library containing the TranslationTable  is located, if tran is specified for import or copy.  
  
## Example: Importing Data

The following instruction imports the contents of myexportfile.xml, overwriting existing occurrences with the same primary key.

     $1 = $ude("import", "misc", "xml:myexportfile.xml","","printerinterval=100;commitinterval=100")

The following instruction imports the file specified in field IMPORTFILE, but will not overwrite the data if it already exists.

     $1 = $ude("import", "misc", IMPORTFILE,"","supersede=false")

**Related Information**  

[$ude export](ude_export.md "Export data from the Repository.")

[$ude copy](ude_copy.md "Copy or convert data from one format to another.")

[$ude compile](ude_compile.md "Compile development objects in the Repository.")

Zip Files

Syntax of File and Directory Names