[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.3

Uniface 9.3 features support for easier deployment, improved mobile application GUI, and introduces a new implementation of the cross-reference feature. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9 application into Uniface 9.3. 

Table 1. New and Changed Functionality in Uniface 9.3 Functionality |  Description |  More Information  
---|---|---  
Easy deployment |  A new standardized deployment mechanism is introduced that significantly simplifies application deployment. Uniface applications can now be deployed directly as Uniface deployment archive files (*.uar), and these now use the zip compression format. All application resources (including components, global objects, descriptors, and other files) are available as compiled files in one or more archives and can be used without unpacking them.  New configuration settings make it possible to update deployed applications simply by adding the location of the updated archive file to the application's assignment file, without stopping and restarting Uniface Routers and Servers.  The classic deployment mechanism, featuring component files, DOL files, and URR files, is still supported, although DOL and URR files now use the zip compression format.  The UAR, DOL, and URR files can be inspected and updated using standard compression tools.  |  [Uniface 9.3: Changes in Deployment](u93changesInDeployment.md "Uniface 9.3 introduces a significant new approach to deploying Uniface applications, making deployment easier and more consistent. For existing applications, the classic deployment approach used in earlier Uniface versions continues to be supported.")  
Compilation |  It is now possible to compile all objects as files in a fixed directory structure on the file system, instead of components as files, and global objects and descriptors in the Repository. This makes it easier to use the new standardized approach to deploying applications. |  [Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")  
Cross-reference facilities |  Cross-reference data identifies where objects are used or referenced in application sources. Uniface 9 introduces new facilities for generating, maintaining, reporting, and using this cross-reference information.  ![Note icon](../images/note_icon.gif)Note: The Uniface 9 cross-reference functionality is a completely new implementation, which provides extended coverage and more flexibility than the Uniface 8.4 cross-reference implementation.  |  [Uniface 9.3: Changes in Cross-Reference Functionality](u93changesInCrossReference.md "Uniface 9 features a completely new implementation of cross-reference functionality. Both the facilities used to generate and update cross-reference data, and the ways in which the data is stored, have changed.") [Cross-Reference Data and Facilities](CROSS_REFERENCE_DATA.md "Cross-reference data identifies where objects are used or referenced in application sources. For example, it can identify all the components that use a specific entity, and where and how the entity is referenced \(in component structure, or at a particular line in a trigger\). Uniface provides facilities for generating, maintaining, reporting, and using this cross-reference information.")  
Proc listing enhancements |  It is now possible to generate Proc listings for menus and global Proc, as well as for components. The naming convention for Proc listing files has changed and Proc listings themselves provide better source and line numbering.  Level 2 listings can report all the information about the compiled object, including compile phase information, errors, warnings and info messages.  The $ude exist, delete, and load operations can be used with listing files. |  [Proc Listings](ProcListings.md "A Proc listing is an ASCII file containing a concatenated list of all the compiled Proc in a component, startup shell, menu, or global Proc. Separate Proc listings are generated for Proc in entity collection and entity occurrence triggers.")  
Mobile application enhancements |  A Uniface Setup utility now enables the user to configure hot keys on the mobile device. |  [Assigning Actions to Hot Keys on Windows CE Devices](configuringHotKeysOnMobileDevices.md "Using the Uniface Setup utility, users can assign application actions to mobile device keys.")  
Field navigation has been improved so that Uniface automatically scrolls to the field that is given focus by the $prompt Proc function.  |  [$prompt](prompt.md "Return or set the position for the cursor when the current Proc module ends.")  
The new widget properties Bottom Line and Show ellipsis have been introduced to enhance the mobile user interface.  |  [Bottom Line](Underline.md "If enabled, displays the field with an underline rather than a frame border.") [Show Ellipsis](ShowEllipsis.md "If enabled, displays an ellipsis \(\) if there is more data than fits in a text field.")  
It is possible to replace the X button in the task bar with an OK button using the OK Button window property. |  [OK Button (Mobile)](okbutton_mobile.md "Displays an OK button in the task bar of a mobile device, instead of an X.")  
Email enhancements |  Unicode is now supported in the message text and subject of sent and received messages. The UPOPMAIL component API now supports SMTP authentication via security drivers. To handle this, the SetSecurity and GetSecurity operations have been added, and the LogonSMTP and send operations have been updated.  |  [UPOPMAIL](POPMAIL_componentIntro.md "UPOPMAIL is an internal component that provides operations for sending and receiving email using SMTP and POP3 servers.") [SetSecurity](SetSecurity.md "Defines a driver for the security context for sending mail messages to an SMTP server.") [GetSecurity](GetSecurity.md "Returns information about the security drivers that make up the current security context.")  
The Uniface Security Driver API has been extended to handle the SMTP security |  [Security Drivers for SMTP Authentication](UNIFACE_security_driver2.md "Uniface provides security drivers for some SASL \(Simple Authentication and Security Layer\) mechanisms for SMTP authentication. You can create your own implementations of SASL authentication mechanisms using the Security Driver API.") [APIs: Security Driver](SecurityDriverAPIIntro.md "Uniface provides an API for creating custom client/server and SMTP security drivers. The API include files for the C compiler and libraries are provided in the Uniface\\3gl directory.")  
Widget enhancements for grid widget and mobile applications |  The associated labels of grid widget columns can now be changed dynamically using the new $labelproperties Proc function |  [$labelproperties](labelproperties.md "Get and set the text of an attached label.")  
The Bottom Line property displays fields with an underline rather than a frame.  |  [Bottom Line](Underline.md "If enabled, displays the field with an underline rather than a frame border.")  
The Show Ellipsis property adds an ellipsis to data when there is more data in the field than can be displayed. Clicking the ellipsis positions the cursor at the end of the data.  |  [Show Ellipsis](ShowEllipsis.md "If enabled, displays an ellipsis \(\) if there is more data than fits in a text field.")  
Documentation enhancements |  The Uniface Library now includes documentation on the Database Connector Interface, the API that enables you to build your own database connectors. This was previously available as the Database Connector Cookbook. |  [Database Connector Interface](UNIFACE_DBMS_connector_interface.md "Uniface provides an API for building your own database connectors.")  
  
**Subtopics**

  * [Uniface 9.3: Changes in Deployment](u93changesInDeployment.md)  
Uniface 9.3 introduces a significant new approach to deploying Uniface applications, making deployment easier and more consistent. For existing applications, the classic deployment approach used in earlier Uniface versions continues to be supported. 
  * [Uniface 9.3: Changes in Cross-Reference Functionality](u93changesInCrossReference.md)  
Uniface 9 features a completely new implementation of cross-reference functionality. Both the facilities used to generate and update cross-reference data, and the ways in which the data is stored, have changed.
  * [Uniface 9.3: Changes in Proc](u93changesInProc.md)  
New Proc instructions have been added and existing Proc has been enhanced. 
  * [Uniface 9.3: Changes in Assignment Settings](u93changesInAssignments.md)  
A number of changes have been made to assignment files and sections. 
  * [Uniface 9.3: Changes in Command Line Switches](u93changesInCommandLineSwitches.md)  
Changes have been made to the functionality of some command line switches and subswitches

**Changes in Other Versions**  

[What's New in Uniface 9.6.06](u9606WhatsNew.md "Uniface 9.6.06 provides a number of enhancements, primarily for Struct and web functionality. It also consolidates all updates and bug fixes in patches since the 9.6.05 release.")

[What's New in Uniface 9.6.05](u9605WhatsNew.md "Uniface 9.6.05 provides currency enhancements and fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.04](u9604WhatsNew.md "Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.01](u96WhatsNew.md "Uniface 9.6 adds significant new functionality in the areas of GUI support, web applications, complex parameter support, and database and operating system support.")

What's New in Uniface 9.5

What's New in Uniface 9.4

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")