[📋 Table of Contents](../toc.md)

---

# File-Naming Considerations on Unix

Unix uses the following naming conventions:

  * File: {Directory /}FileName, for example uniface/readme. 

  * Directory: Directory/.

In path and file names, periods and other special characters are passed 'as is' to the operating system. Uniface does not check the syntax of any such path name or file name. 

To keep file and directory names as generic as possible in file management Proc, use Uniface logicals in your assignment file to prefix the names with a Unix-specific home. See Guidelines for Writing Platform-Independent Proc.

**Related Information**  

Syntax of File and Directory Names