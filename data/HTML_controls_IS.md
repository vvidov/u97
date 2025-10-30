[📋 Table of Contents](../toc.md)

---

# Widgets: Static Server Pages

Widgets for static server pages (USPs) are HTML controls that determine how data is represented in the web page. Compared to the widgets available for forms and dynamic server pages, HTML controls are fewer in number and have a more limited set of properties. 

In the HTML layout of USPs, the widgets are represented by Uniface-specific XHTML tags, which are automatically inserted when copying the component structure to the layout. For more information, see Uniface XHTML Elements for Static Server Pages.

At runtime, webgen uses these tags to generate and populate the HTML controls in the web page with the actual data. You can configure the XHTML that is generated for fields and labels by editing XHTML tags and adding settings to the application assignment file. For more information, see [Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md "The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.").

Table 1. Uniface-Supported HTML Controls HTML control |  Explanation  
---|---  
[Button](Button_HTML_control.md "USP widget that enables the user to submit data or send instructions to the server by clicking a button.") |  Click to submit the Web page.  
[Checkbox](Check_Box_HTML_control.md "Widget for a Boolean field in a static server pages, which enables the user to switch between true and false by clicking the checkbox.") |  Switch between true and false.  
[FileUpload](FileUpload_HTML_control.md "USP widget that enables the user to select a file to be submitted to the server.") |  Select a file.  
Hyperlink |  Link to another Web page.  
Image |  Display an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.  
List |  Select one or more options from a list.  
Menu |  Select an option from a drop-down list  
Picture |  Display an image.  
RadioButton |  Select one of several options.  
Raw HTML |  Define HTML elements such as frames and paragraphs, and to define dynamic behavior in scripting.   
Text |  Input and display data on a single line.  
TextArea |  Input and display data for multiple lines.  
  
**Subtopics**

  * Text  
USP widget for a displaying and editing a single-line text field.
  * TextArea  
USP widget for displaying and editing a multi-line text field. 
  * [Button](Button_HTML_control.md)  
USP widget that enables the user to submit data or send instructions to the server by clicking a button.
  * [Checkbox](Check_Box_HTML_control.md)  
Widget for a Boolean field in a static server pages, which enables the user to switch between true and false by clicking the checkbox. 
  * [FileUpload](FileUpload_HTML_control.md)  
USP widget that enables the user to select a file to be submitted to the server.
  * Hyperlink  
USP widget for a text hyperlink. (To use an image as a hyperlink, use the Image USP widget.) 
  * Image  
USP widget that displays an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.
  * List  
USP widget that displays the field as a list of possible values, of which one or more can be selected.
  * Menu  
USP widget that displays the field as a drop-down list of possible values, of which one or more can be selected. 
  * Picture  
USP widget that displays an image located in a directory defined at runtime, based on assignment settings.
  * RadioButton  
USP widget that displays a set of mutually exclusive choices, each of which is a radio button. 
  * Raw HTML  
USP widget for defining HTML elements such as frames and paragraphs, and to define dynamic behavior in scripting. 

**Related Information**  

Widgets

[Widgets for Static Server Pages](HTML_Controls.md "Widgets for static server pages \(USPs\) are Uniface-supported HTML controls that determine how data is represented in the web page.")