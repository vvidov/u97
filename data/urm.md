[📋 Table of Contents](../toc.md)

---

# urm

Executable for the Uniface Resource Manager, a command line utility for creating and manipulating Uniface archive files and other resources, files and DBMS tables.

urm {Switches} Operation Source{+ Source}{Destination} {Options} 

Source and Destination can be specified using the following syntax:

{Extension | LogicalPath:}Profile

## Switches

  * [/asn](asn.md "Specify the assignment file used by the application.")

  * [/dir](dir.md "Specify the working directory for a Uniface application.")

  * [/log](log.md "Provide logon information to a database or network.")

  * [/plg](plg.md "Puts messages in the specified log file.")

  * [/pri](pri.md "Specify the types of messages sent to the message frame or log file.")

  * /who

## Parameters

  * Operationaction to perform using the Source as input and Destination as output 

    * copycopy files from a source to a target directory or zip file. See [urm copy](urm_copy.md "Copy files from a source to a target directory or zip file.").

    * deletedelete files from a directory or zip file. 

    * entitycopycopy data from one DBMS or file to another. See [urm entitycopy](urm_entitycopy.md "Copy data from one DBMS or file to another.").

    * listlist files in directory or zip file to an optional destination. 

    * mergemerge one or more source zip files into one destination zip file. See urm merge.

    * movemove files from a source to target directory or zip file. See urm move.

    * renamerename files in a directory or archive file. 

    * touchchange the date of the file in a directory or zip file. 

    * showshow the version, readme file, or contents of the specified archive file, or validate the contents. See urm show.

    * splitsplit an archive file or resources on the $RSO path into one or more archive files based on object, library, and language. See urm split.

    * helpshow syntax summary for urm. It can take one of the other operations as a parameter. For example urm help split

  * Sourcename of an archive file or directory containing Uniface objects, or a path logical, that points to the source location of objects. It is possible to specify multiple sources using the + symbol. For operation entitycopy, it can be a database path.

  * Destinationname of an archive file or directory, or a logical that points to an output location, such as $RES. For operation entitycopy, it can be a database path. Not applicable for the show and split operations. 

  * Optionsoperation-specific parameters. See 

  * Extensionzip file on which to perform the operation. Supported file extensions are .zip, .uar, .dol, .urr, and .dis.

  * LogicalPathlogical that specifies a path to a directory location, such as $RSO and $RES. 

  * Profilestring identifying the source or destination files for the operation; can include wildcards. If the Extension is specified for the destination, multiple source files can be merged into a single destination.

## Options

For options that are specific to copy, entitycopy, show, and split, see the operation descriptions.

Table 1. Common Options Option |  Description |  Applies To  
---|---|---  
-after=yyyymmdd {hhnnss} | today -before=yyyymmdd {hhnnss} | today |  Specify date of files. The following separators are allowed: - (hyphen), / (slash), and : (colon).  ![Note icon](../images/note_icon.gif)Note: The date format differs from the date format in the /aft and /bef switches. |  copy  
delete  
list  
move  
rename  
touch  
-noSubDir |  Do not process subdirectories |  copy  
delete  
list  
move  
rename  
touch  
-noUpdate |  Display the operation and its results, but do not actually perform the operation. |  entitycopy split  
-silent |  Perform operations silently, without displaying messages. |  copy  
delete  
entitycopy  
list  
merge  
move  
rename  
touch  
  
## Description

The Uniface Resource Manager (urm) is a command-line utility that can be used to manipulate Uniface archives, files, and DBMS tables. You can run urm on any platform that supports the Uniface runtime environment. 

Except for entitycopy, which can copy data to and from a database, urm operations are intended for manipulating archive or zip files. Except on mainframes, they also work on normal files. Unless the -NoSubDir option is used, all file operations process all files in all subdirectories. 

## Assignment File

Uniface always loads the usys:usys.asn when running the urm, and thereafter it looks for the following assignment files:

  1. Assignment file specified by the /asn command line switch. 

  2. urm.asn if not 1. 

  3. usys:urm.asn if not 1 or 2\. 

## Wildcards

Wildcards are allowed. For example, the following command copies objects from the locations specified on the $RES path to an archive file:

     urm copy $RES:* NewArchive.uar:*

The following command shows all *.c files that have a associated *.bak file:

     urm list *.bak *.c 

You can use %d in the destination profile to add the file date and time (YYYYMMDDHHNNSSTT) to the filename. 

The following command is useful when merging several directories with the same file names. 

     urm rename Dir\FIL*.fil NewDir\FIL*%d.fil 	  	

**Subtopics**

  * [urm copy](urm_copy.md)  
Copy files from a source to a target directory or zip file.
  * [urm entitycopy](urm_entitycopy.md)  
Copy data from one DBMS or file to another. 
  * urm merge  
Merge one or more source zip files into one destination zip file.
  * urm move  
Move files from a source to target directory or zip file.
  * urm show  
Show the version, readme file, or contents of one or more archive files, or validate the contents.
  * urm split  
Creates one or more archive files based on object, library, and language.

**Related Information**  

[Resource Manager](ResourceManager.md "The Uniface Resource Manager \(URM\) is a command-line utility for manipulating Uniface application resources. It features zip file manipulation functions, conversion operations for updating UAR, DOL, URR, and DIS files, and support for the standardized archive directory structure and file redirection mechanisms.")

[Update a Deployed Application](UpdateADeployedApplication.md "You can deploy a new version of an application, or just a updated set of objects, without shutting down the Uniface Router and application servers.")