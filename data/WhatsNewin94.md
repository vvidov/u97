[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.4

Uniface 9.4 provides major enhancements in the areas of Web development, Uniface product integration, national language support, HTML email, and encoding and decoding.

Uniface 9.4 features:

  * Support for creating and deploying rich internet applications (RIA) using a new web development paradigm which fully supports AJAX concepts

  * Enhanced National Language Support (NLS), featuring locale-based sorting, data formatting, currency display, and string searching.

  * Support for sending HTML email in Uniface applications

  * Improved migration of Uniface 8 USPs to Uniface 9

  * Proc-based encoding and decoding for security and encryption

Table 1. Changes in Uniface 9.4 Change |  Impact |  More Information  
---|---|---  
Support for Rich Internet Application development and deployment |  Uniface introduces a new component type, the Dynamic Server Page (DSP), that enables you to develop rich internet applications that are more interactive, faster, and flexible than the ones you can create with static server pages (USPs).  |  [Uniface 9.4: Web Development Enhancements](u94RIASupport.md "Uniface 9.4 features support for rich internet applications \(RIA\) that are more interactive, faster, and more flexible, as well as enhancements in the way static server pages \(USPs\) are developed.")  
USP enhancements |  As a result of the introduction of DSPs, the way that USPs are developed and stored has also been enhanced.

  * Server page layouts can be stored externally as one or more files, making it possible to have separate layouts for headers, footers, and bodies.
  * A source-based layout editor is now available for maintaining the server pages. This is in addition to the graphical editor that is already available.
  * Migration from Uniface 8.4 is easier
  * The procedure for defining the layout has changed 
  * Remote debugging is preconfigured

![Note icon](../images/note_icon.gif)Note: The traditional Uniface server page components (USPs) are now known as static server pages.  |  [Uniface 9.4: Web Development Enhancements](u94RIASupport.md "Uniface 9.4 features support for rich internet applications \(RIA\) that are more interactive, faster, and more flexible, as well as enhancements in the way static server pages \(USPs\) are developed.")  
Uniface Product Integration |  ![Note icon](../images/note_icon.gif)Note: Uniface 9.4 integrated several Uniface products into a single application suite. However, Uniface Flow and Uniface View are no longer delivered in Uniface 9. Changes made to the directory structure and configuration still apply. |  [Uniface 9.4: Uniface Product Integration](u94APSintegration.md "Uniface 9.4 integrated several Uniface products into a single application suite. However, Uniface Flow and Uniface View are no longer delivered in Uniface 9. Changes made to the directory structure and configuration still apply.")  
NLS enhancements |  Uniface can now format numeric, floating point, and date and time data to conform to the conventions of the language and country (that is, the locale). It can detect the client locale and time zone, and handle differences between client and server time zones.  Uniface now also supports sorting, normalization, and case-bending of Unicode characters. As a result, the functionality for sorting, case conversion, and searching using syntax strings has been enhanced. New assignment settings, Proc functions, and display formats have been introduced to enable you to control the ways in which Uniface formats, displays, sorts, and searches data. Some existing Proc instructions have also been enhanced. |  [Uniface 9.4: NLS Enhancements](u94NlsEnhancements.md "Uniface 9.4 introduces processing rules for formatting, sorting, and searching data that are based on the language variation used in a given country.")  
Sorting enhancements |  In addition to being able to take locale into account when sorting, multi-level sorting is now supported for both entities and lists. This enables you to specify a sort on several fields, each with its own sort options. New sort options have been added that enable you to perform case-insensitive searching, eliminate duplicates, and sort string data in numeric order or by hierarchical level. New Proc functions have been added for sorting lists with sublists. |  [Sorting Data in Proc](SortingListsAndHitlists.md "Uniface provides Proc instructions for sorting entity occurrences in hitlists and lists created in Proc. It is possible to perform multi-level sorting, enabling you to sort by several fields, each with its own sort criteria.") [Lists and Sublists](Lists_of_items.md "A list is a group of related items homogeneous items collected into a single unit, the list. Every item in a list is assumed to have the same structure.")  
Proc-based encoding and decoding for security and encryption |  The new Proc functions $encode and $decode support a variety of encoding and encryption algorithms that enable you to:

  * Encrypt and decrypt data
  * Encode confidential data using hash functions such as MD5
  * Encode and decode data in other encoding schemes, such as Base64, hexadecimal and URL-based encoding. 
  * Convert data between Uniface raw and string data types.

|  [$encode](encode.md "Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.") and [$decode](decode.md "Decrypt or decode data, or verify a message by means of a digital signature.")  
HTML email support |  The Uniface component API for email integration has been enhanced to support sending HTML email, including attachments and inline objects.  |  [UPOPMAIL](POPMAIL_componentIntro.md "UPOPMAIL is an internal component that provides operations for sending and receiving email using SMTP and POP3 servers.")  
The default value of the UseRunPrefix servlet setting has been changed to false |  As a result:

  * Relative paths do not cause errors.
  * The URL of a server page should not contain the run prefix. 
  * The value of the WEBAPPURL setting, if set, is ignored.

|  [UseRunPrefix](USERUNPREFIX.md "Specifies whether the WRD should handle references to documents on relative paths \(such as ../css/applic.css\).")  
As of patch R102, the default behavior of forms on mobile devices has changed.  |  Assuming the size of the form is the same as or smaller than the screen, a form is no longer maximized if the Caption property is True or if the Window Type property is set to Secondary. |  [Defining Non-Maximized Forms for Windows CE](definingnonMaximizedFormsforMobile.md "Normal mobile applications have windows that are maximized and not resizable, and this is the default behavior of Uniface forms on mobile devices. It is possible to define non-maximized forms, but this is not standard mobile behavior.")  
The ability to implement filter plugins was added in R104. |  Uniface provides a generic mechanism that enables you to add your own JavaScript or HTML to web pages generated from DSPs and USPs.  ![Note icon](../images/note_icon.gif)Note: Such a plug-in was originally delivered for the Gomez Actual Experience XF, but this was removed from Uniface in 9.7.01. |  [Creating a Web Output Filter Plug-in](CreatingWebOutputFilterPlugin.md "Uniface provides a generic mechanism that enables you to add your own JavaScript or HTML to web pages generated from DSPs and USPs.")  
  
**Subtopics**

  * [Uniface 9.4: Web Development Enhancements](u94RIASupport.md)  
Uniface 9.4 features support for rich internet applications (RIA) that are more interactive, faster, and more flexible, as well as enhancements in the way static server pages (USPs) are developed.
  * [Uniface 9.4: Uniface Product Integration](u94APSintegration.md)  
Uniface 9.4 integrated several Uniface products into a single application suite. However, Uniface Flow and Uniface View are no longer delivered in Uniface 9. Changes made to the directory structure and configuration still apply.
  * [Uniface 9.4: NLS Enhancements](u94NlsEnhancements.md)  
Uniface 9.4 introduces processing rules for formatting, sorting, and searching data that are based on the language variation used in a given country. 
  * [Uniface 9.4: Changes in Proc](u94changesInProc.md)  
New Proc instructions have been added and existing Proc has been enhanced. 
  * [Uniface 9.4: Changes in Assignment Settings](u94changesInAssignments.md)  
A number of changes have been made to assignment settings. 

**Changes in Other Versions**  

[What's New in Uniface 9.6.06](u9606WhatsNew.md "Uniface 9.6.06 provides a number of enhancements, primarily for Struct and web functionality. It also consolidates all updates and bug fixes in patches since the 9.6.05 release.")

[What's New in Uniface 9.6.05](u9605WhatsNew.md "Uniface 9.6.05 provides currency enhancements and fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.04](u9604WhatsNew.md "Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.01](u96WhatsNew.md "Uniface 9.6 adds significant new functionality in the areas of GUI support, web applications, complex parameter support, and database and operating system support.")

What's New in Uniface 9.5

[What's New in Uniface 9.3](WhatsNewIn93.md "Uniface 9.3 features support for easier deployment, improved mobile application GUI, and introduces a new implementation of the cross-reference feature. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9 application into Uniface 9.3.")

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")