[📋 Table of Contents](../toc.md)

---

# urm entitycopy

Copy data from one DBMS or file to another. 

urm {Switches} entitycopy Source {+ Source} Destination {Options}

## Switches and Parameters

  * Switchessee urm

  * Sourcesource database path and entity, or an XML file

  * Destinationdestination database path or XML file

  * Optionsadditional parameters. The type of the Source or Target (file or database) can determine whether an option is applicable.

## Options

Options |  Description  
---|---  
-CommitInterval= Interval |  Commit after the specified number of occurrences have been copied. The Destination must be a database.   
-append |  Append the data to the specified file. The Destination must be a file.   
-Mapfile |  Specify the name of a file that maps existing entity and field definitions to new model definitions.   
-noUpdate |  Display the operation and its results, but do not actually perform the operation. The Destination must be a database.  
-nosupersede |  Do not replace existing occurrences. The Destination must be a database.  
-printinterval=Num |  Display a message that reports the number of records copied at an interval that is expressed as a number of occurrences. By default, Interval is 100.   
\--silent |  Copy silently, without displaying messages.  
-sort |  Copy the output in primary key order.  Depending on the database used, if this is not set, the order in the export file may differ in repeated exports, even if nothing has changed.   
-tran=TranslationTable  |  Use the specified database translation table for converting the data.  A database translation table is a keyboard translation table that is used to convert character strings during database input or output.   
-library=TranslationTableLibrary  |  Library in which the TranslationTable  is located.  
-where=SelectionCritirea |  Select the database records to be copied. The Source must specify a database.  
  
## Description

Copy data from the requested entities in the source DBMS or file to the target DBMS or file. The data for the source entity may come from a DBMS or from an XML file. The data for the target entity may be directed to a DBMS or an XML file. 

If either the source DBMS or target DBMS requires a password, you must include it with the /log switch. The /asn switch can also be used to specify an assignment file, which can contain logon information. 

This operation is equivalent to the /cpy command line switch and entitycopy Proc instruction. For more information, see [/cpy](cpy.md "Copy data from one DBMS to another.") and [entitycopy](entitycopy.md "Copy data from one DBMS or file to another.").

## Specifying a Database

To specify a database, use the following syntax: Path:Entity.Model

For the Source, either or both of Entity and Model can contain wildcards, for example DEF:ENT*.MOD*

For the Destination, entity and model names following the Path are ignored.

## Specifying an XML File

To specify an XML file, use the following syntax:  xml:{ZipArchive:}Filename

For example, xml:myxmlfile.xml or xml:ziparchive.zip:myxmlfile.xml

## Example: Using urm entitycopy

Copy data from the database to an XML file in a zip file:

     urm entitycopy DEF:ENT*.MOD* xml:ziparchive.zip:mydata.xml

Copy data from multiple files to a database, and set report on progress every 10 records:

     urm entitycopy xml:D:\data1.xml+xml:D:\data2.xml DEF: -printinterval=10

     8078 - Copy from 'D:\data1.xml' to 'DEF:DEPARTMENT.ORG'.
    8076 - Copied now 10 records/rows.
    8076 - Copied now 20 records/rows.
    8076 - Copied now 30 records/rows.
    8074 - Copied from 'D:\data1.xml' to 'DEF:DEPARTMENT.ORG' total records/rows 35.
    8078 - Copy from 'D:\data2.xml' to 'DEF:EMPLOYEE.ORG'.
    8076 - Copied now 10 records/rows.
    8076 - Copied now 20 records/rows.
    8076 - Copied now 30 records/rows.
    8076 - Copied now 40 records/rows.
    8076 - Copied now 50 records/rows.
    8076 - Copied now 60 records/rows.
    8076 - Copied now 70 records/rows.
    8076 - Copied now 80 records/rows.
    8076 - Copied now 90 records/rows.
    8076 - Copied now 100 records/rows.
    8076 - Copied now 110 records/rows.
    8076 - Copied now 120 records/rows.
    8076 - Copied now 130 records/rows.
    8074 - Copied from 'D:\data2.xml' to 'DEF:EMPLOYEE.ORG' total records/rows 137.

## Example: Copy and Append Data to a File

Use the -append option to copy and append data to the same file:

     urm entitycopy DEF:MYENT.MYMODEL xml:ziparchive.zip:myxmlfile.xml -append

## Example: Copy Specific Records from a Database

Use the -where option to select one or more specific records to copy.

     urm entitycopy DEF:MYENT.MYMODEL xml:mydata.xml -where="SURNAME=Jones"

## Example: Copy and Commit to a Database

Use the -commit option to specify how often to commit. 

     urm entitycopy xml:data.xml DEF: -commit=50 

**Related Information**  

[entitycopy](entitycopy.md "Copy data from one DBMS or file to another.")

[/cpy](cpy.md "Copy data from one DBMS to another.")