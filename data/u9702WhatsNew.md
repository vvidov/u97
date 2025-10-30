[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.7.02

Uniface 9.7.02 introduces significant enhancements in the areas of mobile and web development.

Table 1. What's New in Uniface 9.7.02: General Changes Description |  More Information  
---|---  
The Uniface Development Environment features a new editor for defining startup shells. It makes it easier to create startup shells for different purposes, with different sets of properties for Windows applications, character-based applications, application servers, and mobile apps.  ![Startup Shell Editor](../images/windowsAps.png) |  Define Startup Shell Properties  
  
Table 2. What's New in 9.7.02: Mobile App Development Description |  More Information  
---|---  
Uniface 9.7.02 enables you to generate deployable mobile apps for Android and iOS platforms via the Buildozer service. From the Development Environment, you can login and submit the app definition and resources to the Buildozer service, which then creates installable app packages.  |  [Buildozer](buildozer.md "Buildozer is a build automation and deployment tool for mobile developers. Uniface integrates with Buildozer so that you can build the required app packages for the mobile apps you create with Uniface.") [Build a Mobile App](buildingMobileApps.md "Uniface integrates with Buildozer to build your mobile app into deployable app packages.")  
To build a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on both Android and iOS devices. The properties defined in the startup shell are used to generate a file called appFactory.json that is submitted to a cloud-based app factory to generate the platform-specific binaries for the app. These provide a native wrapper around the dynamic server pages (DSPs) that implement the app functionality.  Unlike other startup shells, the mobile shell has no triggers and an .aps file is not generated. |  [Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.") [Startup Shells for Mobile Apps](appShellForMobile.md "When you develop a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on mobile devices such as phones and tablets.")  
The startup shell editor includes a tool for viewing and maintaining the app resources bundle containing images for icons and spash screens. |  [Prepare a Resource Bundle](preparingResourceBundle.md "To help you prepare a resource bundle with the required directory structure and image files for your mobile app, you can use the Resource Folder Maintenance tool.")  
A Uniface JavaScript plug-in is automatically built into every mobile app. This can be used to retrieve and display license information about third-party libraries that are built into the app. |  Uniface System Information Plug-in  
  
Table 3. What's New in 9.7.02: Web Development Description |  More Information  
---|---  
Syntax error handling for DSP widgets mapped to HTML controls has been significantly enhanced by means of new functions in the Uniface JavaScript API and a new OnSyntaxErrorResolved web trigger |  [Syntax Checking in Dynamic Server Pages](Syntax_Checking_DSPs.md "Uniface always performs server-side syntax checks when data in a dynamic server page \(DSP\) is submitted. It is also possible to perform browser-side syntax checks, so that errors are flagged before incorrect data is submitted to the server.")  
A new OnSyntaxErrorResolved web trigger is available to handle processing after the user has corrected a syntax error. For example, if you implemented your own error handling in an OnSyntaxError trigger, you can reverse the effects using the OnSyntaxErrorResolved web trigger. |  [OnSyntaxErrorResolved](OnSyntaxErrorResolved.md "The OnSyntaxErrorResolved web trigger is used to customize behavior when a field syntax error has been corrected.") [OnSyntaxError](OnSyntaxError.md "The OnSyntaxError web trigger is activated when a field syntax violation is detected in the browser. It can be used to customize or override the default syntax error handling.")  
The OnSyntaxError and OnSyntaxErrorResolved triggers can access information about the specific field syntax error via the getError function of the uniface.Field object. This returns uniface.SyntaxError object, which is generated when the user makes a syntax error or corrects it. It has properties for the error number, error messages and the value of the field that caused the error.  In addition, the Field.getDeclarativeSyntax function provides access to the field's syntax properties, as sent to the browser. (This is in contrast to the getSyntaxProperties function, which only returns field syntax properties that were modified using setSyntaxProperty or setSyntaxProperties). To get the default properties as defined in the field definition, use the new getDeclarativeSyntax function. |  [uniface.SyntaxError](jsUniface_SyntaxError.md "The uniface.SyntaxError object provides access to the error number and message of a field syntax error, and to the incorrect field value that caused the error. It is returned by the Field.getError function when used in the OnSyntaxError and OnSyntaxErrorResolved web triggers.") [getError](jsUniface_getError.md "Returns a uniface.SyntaxError object for the field, if a syntax error occurred.") [getDeclarativeSyntax](jsUniface_getDeclarativeSyntax.md "Return a JavaScript object containing the field syntax properties as defined in the field's definition.")  
Uniface now provides improved field focus control, enabling you to use JavaScript to give focus to a DSP field, and check whether it has focus. New functions are available on the uniface.Field object:

  * focus()
  * hasFocus()

In addition, all HTML input widgets now support the OnBlur web trigger, which is fired when the user tabes or clicks away from the field in the browser. These enhancements can be useful for implementing more responsive error handling, for example, in preventing a user leaving a field if the syntax is incorrect.  These functions and trigger work only with widgets that are mapped to HTML5 controls. They do not work in Dojo JavaScript widgets. |  [focus()](jsUniface_setFocus.md "Gives focus to the HTML input widget of the field.") [hasFocus](jsUniface_hasFocus.md "Returns true if the field's HTML input widget has focus.") [OnBlur](OnBlur.md "The OnBlur web trigger is used to program behavior when the DSP widget loses focus.")  
|   
  
Table 4. What's New in Uniface 9.7.02: Other Changes Description |  More Information  
---|---  
The HTML widget has been upgraded to use the Chromium Embedded Framework 3 (CEF3). As a result: 

  * The HTML widget is now supported on 64-bit platforms.
  * A new LoadError extended trigger is provided that enables you to handle errors returned by the embedded browser. Previously, an error page would be displayed when an error occurred while loading a web page. In the new implementation, a blank page is displayed and the LoadError trigger is fired. You can use this trigger to provide your own error handling.
  * A new property is available to control rendering in the Paint Tableau.

|  [HTML Widget](HtmlWidget.md "The HTML widget renders HTML code \(including HTML, CSS, and JavaScript\) or a web page \(when the field value is a URL prefixed by an ampersand \(&).") [loadError](loadError.md "Use this trigger to notify the user about an invalid URL or other error returned by the embedded browser in the HTML widget.") [GFPRendering](GFPRendering.md "Use this property to control whether the web page content is rendered in the Paint Tableau.")  
The performance of Uniface struct handling has been substantially improved. It is now much faster to query and access nodes in Structs.  |    
The documentation has also been updated as a result of fixes for following software and documentation issues: 

  * 30768
  * 31132
  * 31156
  * 31157
  * 31170
  * 31194

|  Uniface 9.7: Documentation Updates for Patches and Service Packs  
  
**Changes in Other Versions**  

What's New in Uniface 9.7.03

[What's New in Uniface 9.7.01](u9701WhatsNew.md "Uniface 9.7.01 introduces a modernized user interface and Windows GUI enhancements, web enhancements to support mobile platforms, and currency features that include support for Uniface 10 and new DBMS connectors.")

[What's New in Uniface 9.6.07](u9607WhatsNew.md "Uniface 9.6.07/MX06 features enhancements to the UHTTP component to support RESTful services.")

[What's New in Uniface 9.6.06](u9606WhatsNew.md "Uniface 9.6.06 provides a number of enhancements, primarily for Struct and web functionality. It also consolidates all updates and bug fixes in patches since the 9.6.05 release.")

[What's New in Uniface 9.6.05](u9605WhatsNew.md "Uniface 9.6.05 provides currency enhancements and fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.04](u9604WhatsNew.md "Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.01](u96WhatsNew.md "Uniface 9.6 adds significant new functionality in the areas of GUI support, web applications, complex parameter support, and database and operating system support.")

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")