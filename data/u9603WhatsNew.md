[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.6.03

Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches. 

Table 1. What's New in 9.6.03  Description |  More Information  
---|---  
Web Enhancements  
Static server pages have been enhanced so that labels can be bound to fields, making it possible to select a field by selecting its label. For RadioButtons, labels can be associated with the values. You can configure the behavior of the webgen statement, globally or for individual fields, so that it: 

  * Generates a label element, instead of producing plain text. The label can have a for attribute that references the id of the associated field. 
  * Generates a unique id for each field, which can be used to bind the field to labels, or address the field in JavaScript. 

|  [Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md "The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.")  
New placeholder XHTML attributes x-id and x-for are available for USP widgets and labels |  <x-subst type="WidgetType">  
New assignment settings have been introduced to support the id and for attributes in static server pages. |  [$WEBGEN_X_ID_DEFAULT](WEBGEN_X_ID_DEFAULT.md "Determines the default value of the x-id placeholder attribute for fields in static server pages.") [$WEBGEN_X_ID_INSNAME](WEBGEN_X_ID_INSNAME.md "Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute.") [$WEBGEN_X_FOR_DEFAULT](WEBGEN_X_FOR_DEFAULT.md "Determines the default value of the x-for placeholder attribute for attached labels in static server pages.")  
The UHTTP component for handling HTTP requests has been enhanced to support Unicode, and other character sets that Uniface supports, such as Shift_JIS.  |  UHTTP  
The new DB2 U4.0 connector provides native data pagination by means of the offset option of the read statement.  |  [Data Retrieval on DB2](DB2U_DATA_RET_CONSID.md)  
GUI Enhancements  
Uniface 9.6.03 makes it much easier to respond to changes in the layout resulting from form windows being resized and split bars being moved. The Attach to Window Border (Attach) property has been significantly enhanced so that widgets can be attached to split bars, if they are present, instead of the window border. New values enable you to choose whether to resize attached widgets, or maintain the same size and simply move the widget with the border or split bar. |  [Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.")  
The Radio Group widget now supports the Attach and AttachMargin properties. |  [Radio Group](Radio_group.md "The radio group widget is displayed as a set of mutually exclusive choices, each of which is displayed as a radio button.")  
A new extended trigger is available on the Form Container and Tabex widgets. The Resized trigger allows you to control the response of the widget when the widget is resized. For example, you could display a different component when the size is larger or smaller than a specified size. |  [Resized](Resized.md "The extended trigger Resized is fired when the parent form is started, and whenever the widget is resized \(which is only possible if the Attach property is set\).")  
Currency Enhancements  
A new version of the DB2 database connector is available. The DB2 U4.0 connector is supported on all platforms. |  [DB2](DB2_Intro.md "The DB2 database connector enables you to integrate DB2 databases with Uniface.")  
A new version of the TXT connector is available. The TXT U2.0 connector supports Unicode. The uni connector option defines the default Unicode encoding used by the TXT connector, and the /uni assignment switch defines the Unicode encoding to use for a specific entity.  |  [TXT](TXT_Introduction.md "The TXT connector enables you to read and write comma-separated or fixed-length text files. It can be used to exchange data between Uniface and external tools such as spreadsheet applications.") [Support for Unicode in TXT Connector](TXT_UnicodeSupport.md "The TXT U2.0 connector supports Unicode. It is possible to specify different types of Unicode encoding in the same application.") [uni](TXT_uni.md "Connector option that defines the default Unicode encoding used by the TXT connector. The encoding for a specific entity can be specified using the /uni switch in an entity-to-connector assignment.")  
  
## Other Documentation Updates

The documentation has also been updated as a result of fixes for following software and documentation issues: 

  * 30103
  * 30227
  * 30291
  * 30352

For more information, see Uniface 9.6: Documentation Updates for Patches.

**Changes in Other Versions**  

What's New in Uniface 9.6.07

What's New in Uniface 9.6.06

What's New in Uniface 9.6.05

What's New in Uniface 9.6.04

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

What's New in Uniface 9.6.01

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")