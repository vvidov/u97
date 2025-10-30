[📋 Table of Contents](../toc.md)

---

# ERRORDIR

Specifies the path to the parent directory for one or more directories (one for each language) that contain web error message pages. The WRD servlet requires read access to these directories. 

## Description

Usually, the error_en (English) and other error_Lang directories are located in the web application directory, which is located in the document tree of the web server. If this setting is omitted, the default used it the language directory within the web application, for example WEB-INF

![Note icon](../images/note_icon.gif)Note: Do not specify this parameter in a self-contained web application.

**Related Information**  

[Customize WRD Error Messages](Customize_WRD_error_messages.md "Uniface provides a set of WRD error messages, which you can customize to your liking.")