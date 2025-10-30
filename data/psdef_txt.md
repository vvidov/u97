[📋 Table of Contents](../toc.md)

---

# psdef.txt

The psdef.txt file is a configuration file for PostScript printing on Unix platforms. 

## Description

You can edit the psdef.txt to override default font mappings. The file contains other sections as well, but it is recommended that you not. 

A # character at the beginning of any line in this file denotes a comment.

## File Sections

The file is divided into the following sections: 

  * [[FONTS]](_fonts__B1F88FFD3BDB43498BCBDF97583B6C6A.html "The \[FONTS\] section defines logical fonts that override those used by default, when printing to PostScript.")font mappings. For more information, see [Font Support for PostScript Output](FontSupport_for_Postscript.md "Font rendering for PostScript depends on the font files on your machine. Only Adobe PostScript Type 1 fonts are supported for PostScript printing.").

  * [[BACKGROUND] and [FOREGROUND]](_BACKGROUND__and__FOREGROUND_PostScript_3151ABAEB9944AB3A6728EA0FE5474AC.html "The \[BACKGROUND\] and \[FOREGROUND\] sections of psddef.txt determine how PostScript color definitions are mapped to PostScript colors.")color mappings for printing. 

  * [[PAPERS]](_PAPERS_04BDE34C4520D0ADE1A534D7571DB222.html "The \[PAPERS\] section specifies default paper sizes available for printing to PostScript.")paper size definitions. 

  * [[GENERAL]](_GENERAL_6172E9806743598CF8914CF89A62198D.html "The \[GENERAL\] section contains configuration settings for compression and encoding of binary data, such as images.")compression and encoding parameters

**Subtopics**

  * [[FONTS]](_fonts__B1F88FFD3BDB43498BCBDF97583B6C6A.html)  
The [FONTS] section defines logical fonts that override those used by default, when printing to PostScript.
  * [[BACKGROUND] and [FOREGROUND]](_BACKGROUND__and__FOREGROUND_PostScript_3151ABAEB9944AB3A6728EA0FE5474AC.html)  
The [BACKGROUND] and [FOREGROUND] sections of psddef.txt determine how PostScript color definitions are mapped to PostScript colors.
  * [[PAPERS]](_PAPERS_04BDE34C4520D0ADE1A534D7571DB222.html)  
The [PAPERS] section specifies default paper sizes available for printing to PostScript.
  * [[GENERAL]](_GENERAL_6172E9806743598CF8914CF89A62198D.html)  
The [GENERAL] section contains configuration settings for compression and encoding of binary data, such as images.