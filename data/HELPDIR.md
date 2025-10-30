[📋 Table of Contents](../toc.md)

---

# HelpDir

Specifies the location where the online documentation is located. Applicable only for HTML or .hlp.

HelpDir=DirectoryPath

Default value:  |  UnifaceInstallDir\doc\help  
---|---  
File section:  |  [[paths]](_PATHS__785342FA532BCBD24FFA020DB6AED279.html "The \[paths\] section specifies the locations of various software components.")  
  
## Description

This setting is only applicable if the following conditions are met:

  * Online help documentation is available in native format, that is, as HTML files (if HtmlHelp is True) or .hlp files. 

  * Help is invoked in the application using the help Proc statement.

  * The [HELP] INI file section lists the help files that can be called.

![Note icon](../images/note_icon.gif)Note: The WinHelp (.hlp) format is obsolete. The HELPDIR setting is not used to locate HTML Help (.chm) files.

**Related Information**  

[[help]](_HELP__4488E42E1729C7C7D6AA30C67E157DE1.html "The \[help\] section specifies the files to be used when online help is requested \(by the help Proc statement\) within the Development Environment, within displayed messages, or from a Uniface application.")