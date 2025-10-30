[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.6.07

Uniface 9.6.07/MX06 features enhancements to the UHTTP component to support RESTful services.

Table 1. What's New in 9.6.07 Description |  More Information  
---|---  
You can now integrate Uniface applications and cloud-based data storage services such as Amazon, DropBox, Google Drive, and Microsoft OneDrive that provide REST-compliant APIs.  To enable this, the Uniface UHTTP component has been enhanced to support binary file transport. The UHTTP component is Uniface's HTTP client and has operations that enable you to integrate communication with web sites (including REST-compliant services), implement basic browser functionality, and so on. The following operations have been added: 

  * LOAD_FILE_CONTENTSload a file, or part of a file, into the body of a request prior to calling SEND to upload to a REST API.
  * DUMP_FILE_CONTENTSdeclare the response of a SEND operation as a full or partial file download from a REST API.
  * GET_INFOget information about the about the body of the request or response, either before or after the SEND operation.
  * CLOSE_FILEclose the current file that was being used for chunked file transfer. 

|  UHTTP Web Services  
Uniface no longer supports the z/OS platform. |    
Internalized labels of command buttons and check boxes are now documented. |  [Labels](LABELS.md "Labels are development objects that contain text that appears on a presentation component.")  
  
## Other Documentation Updates

The documentation has also been updated as a result of fixes for following software and documentation issues: 

  * 30789
  * 30879
  * 30888

For more information, see Uniface 9.6: Documentation Updates for Patches.

**Changes in Other Versions**  

[What's New in Uniface 9.6.06](u9606WhatsNew.md "Uniface 9.6.06 provides a number of enhancements, primarily for Struct and web functionality. It also consolidates all updates and bug fixes in patches since the 9.6.05 release.")

[What's New in Uniface 9.6.05](u9605WhatsNew.md "Uniface 9.6.05 provides currency enhancements and fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.04](u9604WhatsNew.md "Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

What's New in Uniface 9.6.01

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")