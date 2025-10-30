[📋 Table of Contents](../toc.md)

---

# Syntax Checking in Dynamic Server Pages

Uniface always performs server-side syntax checks when data in a dynamic server page (DSP) is submitted. It is also possible to perform browser-side syntax checks, so that errors are flagged before incorrect data is submitted to the server. 

The Uniface mechanism for client-side syntax checking works as follows:

  1. Uniface checks all fields that meet both the following conditions against the field syntax definition:

     * The field is modified by the user (that is, not via the JavaScript API or on the server)

     * The ClientSyntaxCheck of the field is true or absent (true is the default). 

  2. If the field contains a syntax error, the OnSyntaxError trigger is executed, and some classes are added to the field.

  3. If there is no OnSyntaxError trigger, or it does NOT return false, the error label is filled with the error text, a class is applied to the error label, and the widget-specific error display functionality is invoked. 

Only Dojo widgets have a widget-specific error display, in the form of a text balloon. 

This error checking mechanism is invoked before a (web) trigger or (web) operation is called, for all fields that : 

  * Are in scope
  * Have user modifications
  * Have ClientSyntaxCheck=true or absent

If any of these fields have a syntax error, the trigger or operation is NOT invoked.

Some widgets call the syntax check on-the-fly: widgets that are mapped to the HTML input control do this when the OnChange event occurs, whereas the Dojo editbox does this after every modification (as you type). 

## Enabling and Disabling Syntax Checking in the Browser

By default, the widget property Syntax Check on Browser (ClientSyntaxCheck) is true for widgets that can be edited by the user. It prevents the browser from submitting data that contains syntax errors.

For widgets such as StaticText and RawData, this property is set to False because they cannot be altered by a user entering data. 

In all cases, even if Syntax Check on Browser has been disabled for all fields in the DSP, the data is checked by the server before it is saved. If errors are encountered, the server returns errors to the browser with the name of the incorrect field and the error message. 

You can change the value of this property declaratively or in code. 

## Default Behavior

When browser-based syntax checking is enabled, the syntax check is performed for every field changed by the user. If the user makes a syntax error, such as entering a character in a numeric field, the default behavior depends on whether the DSP widgets are mapped to HTML5 widgets or JavaScript widgets:

  * In HTML widgets, the behavior is flagged only after the user moves to another field.

An error message is displayed only if a bound error element is present in the layout. This is an HTML element with an id that has the format uflderror:FIELD.ENTITY.MODEL. For example: 
        
        <span id="uflderror:SALUTATION.DETAILS.CUSTOMERS"/></span>

  * In the DoJo widgets, the error is flagged as the user types and a balloon is displayed with the error message.

![Note icon](../images/note_icon.gif)Note: Bound error elements can also be used when the DoJo widget implementations are used. In this case, it will be displayed in both the error balloon tooltip and in the bound element.

For more information, see [Displaying Errors in Dynamic Server Pages](dsiplayingSytaxErrorsInDsps.md "Field syntax and validation errors can be displayed in dynamic server pages by inserting a bound error element in the layout.").

## Customizing Behavior

For the EditBox and TextArea widgets, a syntax check can also be performed in response to a change event in the browser. The OnSyntaxError web trigger enables you to determine what happens when the user enters a value with an invalid syntax in a field. 

This is an extended trigger in which you can script your own preferred behavior in response to a syntax error. You can use this trigger to display or suppress error messages, or display them in another way. For example, you could send the error to a server or display your an alert box of your own design.

If this trigger is not implemented or returns true, Uniface default error handling procedure is followed after the trigger completes.

For more information, see [OnSyntaxError](OnSyntaxError.md "The OnSyntaxError web trigger is activated when a field syntax violation is detected in the browser. It can be used to customize or override the default syntax error handling.").

## Styling Bound Errors

You can use CSS style definitions to show and format the error tags based on pre-defined CSS class names. By default, the bound error element has a class of -uflderror-no-error-. When it is in error, it has a class of -uflderror-in-error- and the field element itself has a highlighting style of -ufld-highlight-error-. 

Table 1. Bound Error Styles  Class Name  |  Applicable To  |  Style Example  
---|---|---  
-uflderror-no-error- |  Bound error element  |  .-uflderror-no-error- {  
visibility: hidden;  
}  
  
-uflderror-in-error- |  Bound error element  |  .-uflderror-in-error- {  
background-color: #DDDDDD;   
text-color: #555555;   
visibility: visible;  
}  

-ufld-highlight-error- |  Field that is in error  |  .-ufld-highlight-error- {  
background-color: #FFCCCC;   
}  

You can add style definitions in a CSS file, or your can add them in the DSP itself. 

![Note icon](../images/note_icon.gif)Note: Uniface delivers a default CSS file called udsp.css, which formats a field in error with a red outline. You can use this file as an example for creating your own CSS file to format these error classes as you wish. 

Figure 1. Bound Syntax Error  
![Syntax error displayed in bound error element](../images/boundErrorTags.png)

For example, in the following illustration, styles have been defined in the DSP header (<head>) for the classes -uflderror-in-error- and -ufld-highlight-error-:

Figure 2. DSP Layout with Bound Error Element and Styles  
![Source view of DSP layout showing styles and bound error element.](../images/boundErrorTagAndStyles.png)

When the user makes an error, the field is highlighted with a different background color, and the error message is displayed with a gray background:

Figure 3. Styled Error  
![Bound error with CSS styles applied.](../images/boundErrorTagsStyled.png)

**Reference**  

[Syntax Check on Browser](clientSyntaxCheck.md "Prevent the browser from sending requests to the server if the field holds syntactically incorrect data.")

[OnSyntaxError](OnSyntaxError.md "The OnSyntaxError web trigger is activated when a field syntax violation is detected in the browser. It can be used to customize or override the default syntax error handling.")

**Related Information**  

[Syntax Checking in Web Applications](Syntax_Checking.md "Uniface always validates data before storing it to ensure that it conforms with field syntax definitions and other validation rules. However, it is also possible to have the browser check some field syntax definitions so that the user gets immediate feedback on possible data entry errors.")

[Displaying Errors in Dynamic Server Pages](dsiplayingSytaxErrorsInDsps.md "Field syntax and validation errors can be displayed in dynamic server pages by inserting a bound error element in the layout.")