[📋 Table of Contents](../toc.md)

---

# uniface.SyntaxError

The uniface.SyntaxError object provides access to the error number and message of a field syntax error, and to the incorrect field value that caused the error. It is returned by the Field.getError function when used in the OnSyntaxError and OnSyntaxErrorResolved web triggers.

## Syntax Error Properties

Property Name |  Description  
---|---  
exceptionCode |  Syntax error code.  
message |  Text of the error message.  
valueInError |  Value of the text input field that caused the syntax error.  
  
## Description

A uniface.SyntaxError object is generated when:

  * The user makes a syntax error in a field, which causes the OnSyntaxError web trigger to be fired. 

  * The user corrects an error, which causes the OnSyntaxErrorResolved web trigger to be fired.

In these triggers, you can access the properties of the uniface.SyntaxError error object using the getError function of the field. For more information, see [getError](jsUniface_getError.md "Returns a uniface.SyntaxError object for the field, if a syntax error occurred.").

## Example: Using uniface.SyntaxError

For example, in the following code, the OnSyntaxError web trigger is used to display an alert box with the information about the error and the field it applies to. This trigger is activated when the browser detects a syntax error.

     webtrigger OnSyntaxError
    scope
       input
    endscope
    
    javascript
      //; this = the current field
      var vError = 'Error: ' +  this.getError().exceptionCode + this.getError().message + '\n'; ![Reference to callout number 1](../images/zzCallout1.png)
      vError += 'in field ' + this.getLabel().getValue()  + '.\n'
      vError += 'The incorrect value is: ' this.getError().valueInError;
    
      alert(vError); ![Reference to callout number 2](../images/zzCallout2.png)
      return true    ![Reference to callout number 3](../images/zzCallout3.png)
    endjavascript

![Callout number 1](../images/zzCallout1.png)|  Declare a variable called vError and assign a value that contains the error information, assembled using the functions of the uniface.Field object.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Display an alert with contents of the vError variable.  
![Callout number 3](../images/zzCallout3.png)|  Return true to enable the default Uniface error handling, which puts a red border around the field.  

**Related Information**  

Syntax Checking in Dynamic Server Pages

[getError](jsUniface_getError.md "Returns a uniface.SyntaxError object for the field, if a syntax error occurred.")

OnSyntaxError

OnSyntaxErrorResolved