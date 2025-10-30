[📋 Table of Contents](../toc.md)

---

# Names of Uniface Objects

When naming Uniface objects, use the allowed syntax for the object name and avoid using words that are reserved for use within Uniface and your own environment, including your operating systems and DBMSs. 

![Note icon](../images/note_icon.gif)Note:  Your DBMSs, networks, and operating systems have their own naming rules which can affect your applications. See your DBMS, network, and operating system documentation for more information. 

Within Uniface, all object names are mapped to uppercase, so you cannot use case to distinguish between object names. Thus myobject, myObject, and MYOBJECT are all considered to be the same.

Table 1. Naming Rules for Uniface Objects Uniface object  |  Max length (in bytes)  |  Notes   
---|---|---  
Application model  |  32  |  1, 2, 3, 4  
Break frame  |  32  |  1, 2, 3, 4, 5  
Component (form, service, or report)  |  16  |  1, 2, 3, 4, 6, 7, 8  
Component template  |  16  |  1, 2, 3, 4, 7, 8  
Constant (global or component)  |  32  |  1, 2, 5, 4, 7  
Counter  |  16  |  1, 2, 3  
Device translation table  |  16  |  1, 2, 4  
Entity  |  32  |  1, 2, 3, 4, 5, 9, 10, 11, 12  
Entity interface template  |  32  |  1, 2, 3, 5, 13  
Field  |  32  |  1, 2, 3, 4, 5  
Field interface template  |  32  |  1, 2, 3, 4, 13  
Field layout template  |  32  |  1, 2, 3, 4, 13  
Field syntax template  |  32  |  1, 2, 3, 4, 13  
Field template  |  32  |  1, 2, 3, 4, 5, 13  
Glyph  |  16  |  1, 2, 4  
Help text  |  16  |  1, 2, 4  
Host |  15 |  1, 2, 14  
Keyboard translation table  |  16  |  1, 2, 4  
Language  |  3  |  1, 2  
Library  |  16  |  1, 2, 15  
Logical widget name  |  16  |  2, 3, 4, 16  
Menu  |  16  |  1, 2, 4  
Menu bar  |  16  |  1, 2, 4  
Message  |  16  |  1, 2, 4  
Operation  |  16  |  1, 3, 4, 5  
Panel  |  16  |  1, 2, 4  
Parameter  |  32  |  1, 2, 3  
Print job model  |  16  |  1, 2, 3, 4  
Proc label  |  16  |  1, 2,   
Proc module  |  16  |  1, 2, 4, 15  
Relationship name  |  32  |  1, 2, 3, 4  
Startup shell  |  16  |  1, 2, 3, 4, 6, 7  
Variable (global, component, or local)  |  32  |  1, 2, 3, 4, 17  
Version control branch  |  3  |  18  
Version control release  |  16  |  1, 2  
Version control version  |  16  |  19  
  
## Names of Tables and Files for Entities

DBMS tables and files created for entities are named in UPPERCASE. If this is a problem, you can use assignments to direct entities to the preferred DBMS table or file name. 

## Names of Other Files

When an operating system file is created by compiling an object, such as a startup shell or component, that file is named in lowercase if the operating system supports mixed case. 

**Related Information**  

Reserved Words

____________________

1|  Any combination of letters (AZ), digits (09), and underscores (_) is valid.   
---|---  
2|  Do not use any reserved words. For more information, see Reserved Words..  
---|---  
3|  The first character must be a letter (AZ).   
---|---  
4|  Avoid names starting with the letter U to prevent conflict with Uniface objects.   
---|---  
5|  The name can include, but must not begin with, one dollar symbol ($).   
---|---  
6|  Consider the limits of the target operating system when you select the name of a startup shell or component. When you compile a startup shell or component, Uniface creates a file named shell .aps, form.frm, service.svc, or report.rpt.   
---|---  
7|  Avoid defining a startup shell and a component with the same name.   
---|---  
8|  Components and component templates share the same name space. It is recommended that you develop a naming convention that allows you to easily distinguish between them.   
---|---  
9|  Avoid names starting with the letter O to prevent conflict with overflow tables or files.   
---|---  
10|  Each entity maps to a table or file with the same name in the target DBMS. If the entity name is longer than the target DBMS allows, you can use assignments to redirect the entity to a table or file with a shorter name.   
---|---  
11|  Depending on how the fields in the entity are defined, Uniface can create an overflow table or file using the entity name preceded by the letter O as its name. The name of the overflow table or file is also restricted to 32 characters, so limit the name of the entity to 31 characters if you expect an overflow table or file to be created.   
---|---  
12|  If the target DBMS or operating system requires table or file names with fewer than 32 characters, you can consider these options: 

  * Use assignments to redirect the entity to a table or file with a shorter name. 
  * Establish a requirement for shorter entity names in your sites standards and guidelines. 

---|---  
13|  Avoid using the names of templates from the meta dictionary.   
---|---  
14|  Specify the host either as a host name or as an IP address. Refer to your platform-specific documentation for the rules for naming the host.  
---|---  
15|  Avoid using the library name USYS. (Instead, use the library SYSTEM_LIBRARY for systemwide objects.)   
---|---  
16|  Valid characters are letters and numbers: A-Z, 0-9  
---|---  
17|  Do not use the library USYS for global variables.   
---|---  
18|  Only letters (AZ and a-z) are valid.   
---|---  
19|  The format of the name must be n.n.n, where each n is any number in the range 0 through 99.   
---|---