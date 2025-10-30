[📋 Table of Contents](../toc.md)

---

# Use Field Value

Determine whether the widget uses the field value to render the content in the widget, or whether the contents can be changed in Proc without affecting the value.

Attribute |  Value  
---|---  
Physical Property Name |  UseFieldValue  
Property Type |  uboolean  
Dynamic? |  Yes  
Default value |  true  
  
## Values

  * trueuse field value

  * falseuse value supplied by widget operation loadHTML or loadURL

## Description

The HTML widget can display the value of the field, or it can show the contents loaded by one of its predefined operations.

If you are using $widgetoperation to call the loadHTML or loadURL widget operation, it is usually not desirable to have the HTML widget respond to changes in the field value. In this case, set Use Field Value to false.

## Example: Loading Content Without Changing the Value

You can use the loadHTML and loadURL widget operations to change the widget content. For example:

     $fieldproperties(F_HTML) = "UseFieldValue=false"
    
    $fieldhandle(F_HTML)->$widgetoperation("loadHTML", "<html>some text</html>")  
    ; or 
    ; $fieldhandle(F_HTML)->$widgetoperation("loadURL",")

## Applies To

[HTML Widget](HtmlWidget.md "The HTML widget renders HTML code \(including HTML, CSS, and JavaScript\) or a web page \(when the field value is a URL prefixed by an ampersand \(&).")