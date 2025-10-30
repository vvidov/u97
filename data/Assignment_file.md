[📋 Table of Contents](../toc.md)

---

# Assignment Files

A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior. 

Each application and Uniface product has its own assignment file, usually with the same name as its startup shell or executable. When you start an application, Uniface builds an internal assignment file from a global assignment file (usys.asn) followed by a local assignment file (for example, myapp.asn). Settings in the local assignment file take precedence over those in the global assignment file.

In fact, it is possible to have multiple global and local assignment files, because one assignment file can reference another assignment file using the #FILE directive. This makes it possible name and organize assignment files to suit your requirements. 

An assignment file is an ASCII or EBCDIC text file (depending on the platform) with the extension .asn, so you can use any ASCII file editor to create or edit assignment files. 

![Note icon](../images/note_icon.gif)Note: If you use non-ASCII characters in an assignment file, you need to save it in the Unicode (UTF-16 or UTF-8) encoding. 

![Note icon](../images/note_icon.gif)Note: On iSeries, if you need to use characters from more than one EBCDIC code page, then you need to save it in the Unicode (UTF-16 or UTF-8) encoding. Also, UTF-16 files can only reside in the IFS. A UTF-8 file must have CCSID 1208, and a UTF-16 file must have CCSID 1200.

## Assignment File Syntax

An assignment file is divided into sections, which organize assignment settings and allow Uniface to check the syntax of your assignments. See Assignment File Sections.

The assignment settings themselves typically have the format :

Setting {=} Value

For more information, see [Assignment Settings](Assignments.md "An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.").

In addition to section headers and settings, an assignment file can include: 

  * #FILE directivesused to include the contents of another assignment file. For more information, see Including Assignment Files.

  * Comment linesdenoted by a semicolon (;). The semicolon can be preceded by spaces and tab characters, but not by other characters. 

![Note icon](../images/note_icon.gif)Note: Comments must be defined on separate lines. They cannot be defined on the same line as an assignment setting.

  * Line continuation markersthe characters %\ can be used to indicate that a path or setting continues on the following line. This can be especially useful in long path specifications, connector parameter lists, or when a line contains strings encrypted by the Pathscrambler utility. 

  * Blank linesto enhance readability by separating groups of related assignments.

## Line Continuation in Assignment Files

Uniface has a limit of 1023 characters per line but not all operating systems support this limit. Long lines are difficult for human users to read and may become even longer when they contain encrypted strings. In such cases, the line continuation marker (%\) can be useful.

When Uniface reads an assignment file containing lines with line continuation markers, the line following the marker is appended to the line having the marker. The marker itself and possible trailing spaces are removed from the line, leading spaces and tabs of the following line are also removed. Spaces or tabs before the %\ marker are not removed. This allows formatting such as the following: 

    [PATHS]
    $DB       ORA:database|((username))|%\
                           ((password))
    $REM_DB   TCP:((machine1+port|user|passwd)) + %\
              DB2:((database.schema|%\
                    db2user|%\
                    db2passwd))

If you have a very long encrypted line, you can break it up in multiple lines using the %\ continuation marker, as long as you dont change, add, or remove any of the characters and do not insert whitespace before the %\. For example: 

    [LOGICALS]
    myloggical = (!ASl4K8FAaXujDGZEnAf7%\
                 nCJl1uyma4QaQsGl2w6/j9Ot!)

When an assignment file containing continuation markers is copied of FTP'd into a physical file on the iSeries, the lines are padded with blanks to fill the fixed record length. Therefore, spaces after %\ are allowed, but no other characters. If some other character follows the marker, the %\ is treated as a literal and not a line continuation marker. 

## Protecting Sensitive Information

Assignment files can contain sensitive information in path definitions, such as user names, passwords, server and database names. To protect this information, you can use the Pathscrambler utility to encrypt path definitions and other information that has been delimited in the assignment file. For more information, see pathscrambler.exe.

## Escaping Literal Characters

Use the caret (^) to escape characters that must be treated as part of the data rather than interpreted by Uniface. This applies to:

  * Encryption or decryption delimiters interpreted by Pathscrambler: (()), (! or !). 

For example, `^!)` will be treated as literal !) and not a decryption end marker.

  * Line continuation characters: %\

For example, `%^\` will be a literal %\ and not a line continuation marker. 

  * The caret symbol itself, when it is not followed by an alphanumeric character or whitespace. 

For example, `^^\` will be literal ^\

  * Other non-alphanumeric and non-whitespace characters that must be treated as a literals.

## Example: Sample Assignment File

     ;sample assignment file
    #file D:\Uniface 10.2.01\common\adm\dbms.asn
    
    [SETTINGS]
    $putmess_logfile   =     D:\Uniface 102 Data\log\mylog.log

## Assignment File Sections

All assignments that follow a section header belong to that section, until another section header is found, or until the end of the file. 

Table 1. Assignment File Sections Section |  Description  
---|---  
[[SETTINGS]](_SETTINGS__819ED0243283EABED1F8815D9E7AC9C4.html "The \[SETTINGS\] section contains settings that control your Uniface application, such as application appearance, I/O behavior, application environment settings, testing, compatibility settings, and so forth.") |  Settings that control your Uniface application, such as application appearance, I/O behavior, application environment settings, testing, compatibility settings, and so forth.  
[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.") |  Connector-specific settings, such as the connector version and connector-specific parameters. The parameters available depend on which connector is in use.  
[[SERVERS]](SERVERS_3DEDED63CD603F933F4C909F6D787900.html "The \[SERVERS\] section specifies the server names \(USTs\) of Uniface Servers, and is used only in the Uniface Router assignment file \(urouter.asn\).") |  Server names (USTs) of Uniface servers; used only in the Uniface Router assignment file (urouter.asn).  
[[PRE_START]](PRE_START_796798AF60A2681A8626B4763AA5BFE9.html "The \[PRE_START\] section specifies Uniface Servers that the Uniface Router should automatically start. Each line specifies a server to be started and provides the same information that a client would provide when requesting a server.") |  USTs of Uniface servers that the Uniface Router should automatically start when the Router starts; used only in the Uniface Router assignment file (urouter.asn).  
[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.") |  Paths to DBMS, network, or GUI drivers. Path assignments can include path-to-connector assignments and path-to-path assignments.  
[[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.") |  Paths to the locations where Uniface must look for Uniface objects. These are usually .uar files but can also be directory paths. Uniface applications use this section to locate all the objects they need.   
[[FILES]](_FILES__A097B5CA084FC4E3FF14603C066412A6.html "Settings in the \[FILES\] section direct non-DBMS files to their actual location.") |  Paths to non-DBMS files.   
[[ENTITIES]](_ENTITIES__EBC890D560D5032A1F079E257B4F72BA.html "Settings in the \[ENTITIES\] assignment file section direct individual entities to a path, give the target database table a different name than the name of the entity, or specify the physical file name for database tables for record-level databases.") |  Paths to individual entities, giving the target database table a different name than the name of the entity, or specifying the physical file name for database tables for record-level databases.  
[[LOGICALS]](_LOGICALS__15A4D2B42206DC1B1A5EFA06E98F7D72.html "Definitions in the \[LOGICALS\] section contain two-part assignments that you can use to establish logical values that can be accessed using the $logical Proc function.") |  Logical value definitions that you can access in your application using the $logical Proc function.   
[[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.") |  Direct the execution of service components to a network path, COM connector, or SOAP connector.  
[[REPORTS_EXEC]](_REPORTS_EXEC__5A0475C2A06117F33D11BD3F6FF6280B.html "Assignments in the section \[REPORTS_EXEC\] direct the execution of report components to a network path specified in the \[PATHS\] section. The report component is then executed by the Uniface server identified by the UST in the path definition.") |  Direct the execution of report components to a network path specified in the [PATHS] section. The report component is then executed by the Uniface server identified by the UST in the path definition.   
[[WIDGETS]](_WIDGETS__2A233020542F99741105D18138EA3CD2.html "The \[WIDGETS\] section specifies logical to physical widget mappings in character mode.") |  Logical to physical widget mappings in character mode  
[[PROXY_SETTINGS]](PROXY_SETTINGS_B7C51DA2329929B520427327E759A6DD.html "The \[PROXY_SETTINGS\] section is used to configure a proxy server for use by the UHTTP component.") |  Proxy settings used by the UHTTP component  
[[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.") |  Uniface 3GL extensions to be made available to the application  
[[XLOGIN]](_XLOGIN__84A7E753A4AAC9FB0FE82B5C77ED4C1F.html "The \[XLOGIN\] section specifies the network paths that require extended login.") |  Network paths requiring extended logon  
[[META_CHARSET]](META_LANGUAGE_7487C3EC8053A6E842D6083E0E0D1509.html "The \[META_CHARSET\] section contains character mappings between Unicode and the character set specified in CharSet, for example \[META_Japanese\] or \[META_Western\].") |  Defining your own mappings between Unicode and the character set specified in LANGUAGE.  
  
**Subtopics**

  * [Assignment Settings](Assignments.md)  
An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior. 
  * Global and Local Assignment Files  
When you start an application, Uniface builds an internal assignment file from a global assignment file (usys.asn) followed by a local assignment file. 
  * Including Assignment Files  
Within an assignment file, you can use the #FILE directive to include the contents of another assignment file. 
  * Default Assignment Files  
Default assignment files for Uniface products and servers are automatically created when you install Uniface. 

**Related Information**  

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")

[Assignment Settings](Assignments.md "An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")