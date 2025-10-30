[📋 Table of Contents](../toc.md)

---

# /cpy

Copy data from one DBMS to another. 

/cpy {/apf} {/com=NumberOfOccurrences} } {/int=IntervalCount} {/nos} {/whr=OccurrenceSpecification} Source Target {Mapping} 

## Switches

  * /apf

  * /com

  * /int

  * /nos

  * /whr

## Parameters

  * Sourcedatabase connector path and entity, or an XML file, to be copied, using the following syntax: 

    * Database object: Path:Entity.Model

Path can specify the default path (DEF, UUU, IDF, or SYS), three-character identifier of a connector (such as XML, DEF, ORA), or a user-defined path (such as $ORA or $MyData). For more information, see Paths and Path Assignments.

Either or both of Entity and Model can contain wildcards, for example DEF:ENT*.MOD*

    * XML file: {ZipArchive:}Filename

For example, myxmlfile.xml or ziparchive.zip:myxmlfile.xml

When a ZipArchive is specified, it is created in the Zip64 format.

    * Uniface 8 TRX file: trx:Filename

  * Targetdestination database path or XML file using the following syntax: 

    * Database objects: Path:

Entity and/or model names following the path are ignored.

    * XML file: xml: or {ZipArchive:}Filename

  * Mappingdefine how to map entities; you can choose one of the following:

    * MapFilename of a file containing the map instructions

    * #use target Repository definitions to map all entities

    * #Entityuse target Repository definitions to map the specified entity

    * #TargetEntity=SourceEntityuse target Repository definitions to map a source entity to a target entity

For more information, see Syntax of File and Directory Names.

## Use With

idfDevelopment Environment

## Description

Copy data from the requested entities in the source DBMS or file to the target DBMS or file. The data for the source entity may come from a DBMS or from an XML file. The data for the target entity may be directed to a DBMS or an XML file. 

The copy process does not consider referential integrity constraints. Because the Source, Target, and MapFile parameters are positional, they must be placed at the end of the command line. Assignment settings determine the actual location of Source, Target, and MapFile. 

If you use the command line switch /cpy in the Uniface Development Environment, the search order for descriptors temporarily behaves as if $SEARCH_DESCRIPTOR DBMS_ONLY is present in the assignment file. 

If the Source is a database, analyze the application models to be exported before using /cpy. Choose Edit ► Analyze Model or use the command line switch /con. You do not need to analyze the application models if the Source is an XML file and you are not using a map file, because these files contain the necessary information.

If you are copying or exporting Repository objects, you should not import or analyze the application model DICT. The required DICT information is already available. 

If either the source DBMS or target DBMS requires a password, you must include it with the /log switch. The /asn switch can also be used to specify an assignment file, which can contain logon information. These switches must be placed before the /cpy switch. 

![Note icon](../images/note_icon.gif)Note: You can also use the entitycopy Proc instruction to copy or convert data.

## Using Files as Source or Target

When you specify files as Source or Target, keep these things in mind: 

  * The default format of source or target files is XML. The Source can be a TRX file (a proprietary file format supported by earlier versions of Uniface), but this file format is not supported for Target.

  * .zip archives are created in the Zip64 format. 

  * On some systems, Uniface cannot distinguish a period (.) in a directory name from a period in the file name within the FileName parameter. This means that if a period occurs anywhere in the file name, Uniface assumes that the file name already has an extension. For example, on OpenVMS, the file [test.beta]xfer receives no file extension. 

  * You can use assignments to locate XML files in the appropriate directory. 

  * On systems that support mixed-case file names, Uniface maps the file specification in FileName to lowercase letters. 

## Using Map Files

You can use map file functionality to specify how data is copied from existing entity and field definitions to new model definitions. The mapping instructions in Mapping describe the entities and fields you want to copy from the Source to the Target. 

You can specify a MapFile to be used, or you can specify that you want map file _functionality_ (the # option), meaning that the definitions and properties for target database objects are taken from the target Repository, rather than from the data in the source database or file.

## Example: Copying from a Database to an XML File

The following example copies contents of the DOCUMENT entity in the application model BOOK from Sybase (using the three-character identifier of the connector) to an XML file named document.xml: 

     /cpy syb:document.book xml:

The following example copies contents of the SALESREP entity from the path $MyData (which is mapped in the assignment file to Oracle) to an XML file named sales.xml: 

     /cpy $MyData:salesrep.company xml:

## Example: Copying from a Database to Another Database

The following example copies the contents of the CUSTOMER entity from solidDB to Oracle, passing a password to Oracle: 

     /log=ora:|myid|mypass /cpy sol:customer.sales ora:

## Example: Copying from an XML File to a Database

The following example copies the data in the file data.xml to a Sybase table: 

     /asn=testing /log=syb:testing|kaye|hoopoe /cpy data.xml syb:

## Example: Copying Using Wildcards

The following example copies all occurrences of EMPLOYEES whose name starts with the letter A and who have an employee number between 100 and 400 to the file employees.xml: 

     /cpy /whr="empname=A*;empno>100&<400" def:employees.company xml:

## Example: Copying Using a Map File

The following example uses the mapping instructions in the file map2 to copy data from an XML file to a Sybase table: 

     /cpy xml:track syb: map2

The following example copies data from an XML file to the default database, specifying that map file functionality is to be used:

     /cpy xml:accounts.xml def: #

## Example: Copying from a Component to an XML File

The following set of command lines copies the form, W_POINT4, to the file gbc.xml. 

     /cpy /whr="ULABEL=W_POINT4; UINHERIT=F; UTRANSACT=0" IDF:UFORM.DICT XML:gbc.xml
    /cpy /apf /whr="UFORM=W_POINT4" IDF:UXGROUP.DICT XML:gbc.xml
    /cpy /apf /whr="UFORM=W_POINT4" IDF:UXFIELD.DICT XML:gbc.xml
    /cpy /apf /whr="U_FORMLIB=W_POINT4" IDF:UXREGS.DICT XML:gbc.xml

**Related Information**  

Data Export, Import, and Conversion

[Data Conversion](ABOUT_UNIFACE_DATA_CONVERSION.md "Uniface enables you to convert data in an entity from one DBMS to another. You can copy data from machine to machine, and from DBMS to DBMS. Using the Convert Data Utility you can convert data between all supported DBMS formats, as well as converting to and from Uniface export files.")

Map Files

entitycopy

urm