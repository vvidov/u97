[📋 Table of Contents](../toc.md)

---

# Use Extended Triggers

Determines whether extended triggers can be fired by the widget. 

"ExtendedTriggers= True | False"

Value  |  Description  
---|---  
True |  Allow the widget's extended triggers to be fired, if they contain code. This is the default for the HTML widget and OCX container widget.  
False |  Prevent extended triggers from being fired, even if they contain code. This is the default for the Edit Box widget.  
  
Attribute |  Value  
---|---  
Physical Property Name| ExtendedTriggers  
Property Type| boolean  
Dynamic?|  Yes for Edit Box and HTML widget, No for OCX Container  
Default value| True for HTML widget and OCX container widget, False for Edit Box.   
  
## OCX Container

For the OCX Container widget, the value of this property depends on the OCX Control that is loaded in the container. It is not a dynamic property. For more information, see Extended Triggers for OCX Container Widgets.

## HTML Widget

For the HTML Widget, this property is dynamic; by default it is true. Unlike other widgets, the HTML widget has no pre-defined extended triggers; you are entirely free to define your own triggers. 

These extended triggers can be called by JavaScript in the HTML widget, as long as the Enable JavaScript widget property is true. In this case, a JavaScript object named unifaceTriggers is created and bound to window object. 

![Note icon](../images/note_icon.gif)Note: Calls to extended triggers are asynchronous, so you cannot define extended triggers with OUT or INOUT parameters, or return values.

## Example: Calling Extended Trigger of HTML Widget

For example, you can call the extended trigger func1 with two parameters param1 and param2, as follows:

     <script language="javascript">
    window.unifaceTriggers('func1,'param1', 'param2');
    </script>

## Applies To

  * HTML Widget
  * OCX Container

**Related Information**  

[Enable JavaScript](EnableJavaScript.md "Specify whether JavaScript is allowed to be executed in the widget.")