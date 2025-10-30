[📋 Table of Contents](../toc.md)

---

# Syntax Check on Browser

Prevent the browser from sending requests to the server if the field holds syntactically incorrect data.

Attribute |  Value  
---|---  
Physical Property Name| ClientSyntaxCheck  
Property Type| uboolean  
Dynamic?| Yes  
Default value| True, but False for non-protected widgets  
  
Value  |  Description  
---|---  
True |  Prevents the browser from sending a request if a field value is syntactically incorrect  
False |  Allows the browser to send the request, even if the content of a field is syntactically incorrect.   
  
## Description

When a field in a DSP has a value that is incorrect according to its syntax definition, the browser does not send any request to the server. However, in some situations you do want the browser to send the request to the server, even if the content of some field is syntactically incorrect. 

To make this possible, clear the Syntax Check on the Browser (ClientSyntaxCheck) property of the field. This does not disable the syntax check; it just makes it possible for the browser to submit a request, even if a field holds syntactically incorrect data. 

By default, the widget property Syntax Check on Browser is true for widgets that can be edited by the user. It prevents the browser from submitting data that contains syntax errors.

For widgets that are available in a non-protected version, such as StaticText and RawData, this property is set to False because they cannot be altered by a user entering data. 

In all cases, even if Syntax Check on Browser has been disabled for all fields in the DSP, the data is checked by the server before it is saved. If errors are encountered, the server returns errors to the browser with the name of the incorrect field and the error message. 

You can change the value of this property declaratively or in code. 

## Applies To

  * AttributesOnly
  * CommandButton
  * Checkbox
  * Datepicker
  * DropdownList
  * FlatButton
  * EditBox
  * ListBox
  * Password
  * Picture
  * PictureButton
  * RadioGroup
  * RawHTML
  * StaticText
  * TextArea