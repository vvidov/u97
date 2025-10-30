[📋 Table of Contents](../toc.md)

---

# File and Directory Naming Considerations on Specific Platforms

The various platforms that Uniface supports have different file and directory naming conventions. If you know that you are writing Proc for local file management on a specific platform, you can use that platforms naming conventions in Proc. 

If you do, the entire Proc string, including the characters used to separate the platform-specific constituents of a full file path, are passed as is by Uniface to the underlying platforms operating system when the component runs. Uniface Proc does _not_ check the syntax of any such string, so this might result in a runtime error if the underlying operating system does not support it.

![Caution icon](../images/caution_icon.jpg)Caution:

Wildcard characters (?, *) in a file or path name are not checked or translated by Uniface.

**Subtopics**

  * [File-Naming Considerations on Microsoft Windows](FileNamingConsiderationsOnMicrosoftWindows.md)  

  * [File-Naming Considerations on Unix](FileNamingConsiderations_UNIX.md)  

  * [File-Naming Considerations on OpenVMS](FileNamingConsiderations_VMS.md)  

  * [File-Naming Considerations on iSeries](FileNamingConsiderations_AS400.md)  
On the iSeries (AS/400), there are two main types of file systemsthe default library system and the Integrated File System (IFS).