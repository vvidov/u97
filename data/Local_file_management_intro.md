[📋 Table of Contents](../toc.md)

---

#  Managing Files in Proc

Uniface Proc instructions enable you to read, write, copy, move, rename, and delete files and directories, either locally or by going through file redirections in your assignment file. Uniface can also read or write directly to zip archives.

Uniface has a generic naming convention for specifying names of files and directories, enabling you to write platform-independent file management Proc. Uniface handles the conversion of this code to platform-specific file and directory names.

You can influence file handling behavior at runtime using assignment settings that determine the EOL character, character set, and file attributes. 

**Subtopics**

  * Proc for File System Management  
Uniface provides Proc statements and functions for managing local files and directories
  * Syntax of File and Directory Names  
You can choose to specify file and directory names generically or using platform-specific namesthe Proc statements and functions for local file system management accept both.
  * [Guidelines for Writing Platform-Independent Proc](GuidelinesForWritingPlatform_independentProc_Intro.md)  
To write Proc code that is independent of the underlying operating system, follow these guidelines when specifying files and directories.
  * File and Directory Naming Considerations on Specific Platforms  
The various platforms that Uniface supports have different file and directory naming conventions. If you know that you are writing Proc for local file management on a specific platform, you can use that platforms naming conventions in Proc. 

**Related Information**  

Zip Files

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")