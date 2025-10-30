[📋 Table of Contents](../toc.md)

---

# Entity and Occurrence Properties in Dynamic Server Pages

In Dynamic Server Page components, you can manipulate the widget properties of entities and occurrences in the runtime component using Proc or JavaScript. It is not possible to set these properties declaratively.

## Setting Properties in Proc

You can modify properties in Proc using:

  * $entityproperties to set one or more properties for all occurrences of the current (outer) entity. The property values can only be applied in the generated web page if this command preceded the webdefinitions command.

  * $CurEntProperties to set a property for a specific (inner) entity.

  * $occproperties to set the properties of an occurrence.

For more information, see [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity."), [$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity."), and [$occproperties](occproperties.md "Return or set the properties of an occurrence.").

## Setting Properties in JavaScript

In JavaScript, you can use the uniface.Entity object and its functions to set entity properties. 

Table 1. JavaScript API Functions for Widget Properties  Member |  Purpose   
---|---  
clearProperties |  Restores the initial presentation properties of the Entity object.  
clearProperty |  Restores the initial value of the specified widget property.  
getProperties |  Returns the properties of the Entity object  
getProperty |  Returns the value of a property of the Entity object  
setProperties |  Sets one or more widget properties for the Entity object.   
setProperty |  Sets the specified widget property for the Entity object to a given value.  
  
In the following example, setProperty is used to set the style:display property a field's parent entity to none. The immediate parent of the field is the Occurrence, and its parent is the Entity.

     ; Detail trigger for field HIDE
    webtrigger
     scope
     endscope
     javascript
       this.getParent().getParent().setProperty("style:display", "none");
     endjavascript
    end

## Widget Properties

Entities and occurrences support the following widget properties. 

Table 2. Background Properties . 

These properties control the appearance and behavior of background colors and images.

Logical Property | Physical Property  | W3C Description  
---|---|---  
Background Image Scrolls | style:background-attachment |   
Background Color | style:background-color |   
Background Image URL | style:background-image | background-image  
Background Image Position | style:background-position |   
Background Image Tile | style:background-repeat |   
  
Table 3. Border Properties . 

These properties control the appearance and behavior of widget borders. 

Logical Property | Physical Property  | W3C Description  
---|---|---  
Border Color | style:border-color |   
Border Style | style:border-style |   
Border Width | style:border-width |   
  
Table 4. Box Properties . 

These properties control the appearance and behavior of block and inline boxes. 

Property | Physical Property | W3C Description  
---|---|---  
Clear | style:clear |   
Mouse Pointer | style:cursor |   
Display Behavior | style:display |   
Float | style:float |   
Overflow | style:overflow |   
Positioning Scheme | style:position |   
Vertical Alignment | style:vertical-align |   
Visibility | style:visibility |   
Z-index | style:z-index |   
  
Table 5. HTML Properties  Logical Property |  Physical Property  |  W3C Description  
---|---|---  
Access Key |  html:accesskey |  accesskey  
Style Class |  html:class |  class  
Disable the Widget |  html:disabled |  disabled  
Read Only |  html:readonly |  readonly  
Tab Index |  html:tabindex |  tabindex  
Tool Tip Text |  html:title |  title  
  
Table 6. List Properties . 

These properties determine the appearance of lists.

Logical Property | Physical Property  | W3C Description  
---|---|---  
List Style Image | style:list-style-image |   
List Style Position | style:list-style-position |   
List Style Type | style:list-style-type |   
  
Table 7. Layout Properties. 

These properties control the field dimensions. 

Logical Property | Physical Property  | W3C Description | Limitations  
---|---|---|---  
Bottom Offset | style:bottom |  | Percentages not supported for CommandButton  
Height | style:height |  | Percentages not supported under Internet Explorer for CommandButton and TextArea:   
Left Offset | style:left |  |   
Margins | style:margin |  | Percentages not supported under Internet Explorer for Picture  
Maximum Height | style:max-height |  | Percentages not supported under Internet Explorer for CommandButton and TextArea:   
Maximum Width | style:max-width |  | Percentages not supported under Internet Explorer for CommandButton  
Minimum Height | style:min-height |  | Percentages not supported under Internet Explorer for CommandButton and TextArea:   
Minimum Width | style:min-width |  | Percentages not supported under Internet Explorer for CommandButton.  
Paddings | style:padding |  | This property has no effect on Internet Explorer 6 for the RadioGroup  
Right Offset | style:right |  |   
Top Offset | style:top |  | Percentages not supported  
Width | style:width |  | Percentages not supported under Internet Explorer for the CommandButton.  
  
Table 8. NLS Properties . 

These properties determine the direction of the text and of embeddings and overrides for the Unicode bidirectional algorithm.

Logical Property | Physical Property  | W3C Description | Limitations  
---|---|---|---  
Direction | style:direction |  | DropdownList, DatePicker: rtl not supported  
Unicode Bidirectional Behavior | style:Unicode-bidi |  |   
  
Table 9. Text Properties . 

These properties control the appearance of text in the field or label.

Logical Property | Physical Property  | W3C Description | Limitations  
---|---|---|---  
Font Family | style:font-family |  |    
Font Variation | style:font-variant |  |    
Font Style | style:font-style |  |    
Font Weight | style:font-weight |  |    
Font Size | style:font-size |  |    
Text Color | style:color |  |    
Text Alignment | style:text-align | [text-align](text.md) |  The value justify is not supported for the EditBox, DropdownList, DatePicker, Password widgets.  
Text Decoration | style:text-decoration | [text-decoration](text.md) | The value blink is not supported under Internet Explorer for the EditBox, CommandButton, DropdownList, TextArea, Plain, Password widgets.  
Text Indent | style:text-indent | [text-indent](text.md) |    
Text Transform | style:text-transform | [text-transform](text.md) |    
Vertical Alignment | style:vertical-align |  |    
Line Height | style:line-height |  |    
Letter Spacing | style:letter-spacing | [letter-spacing](text.md) |    
Word Spacing | style:word-spacing | [word-spacing](text.md) |    
White Space Behavior | style:white-space | [white-space](text.md) |    
Mouse Pointer | style:cursor |  |    
  
Table 10. Uniface Properties . 

Most of these properties represent Uniface properties that have no equivalent in HTML or CSS, or which are used when a from is converted to a DSP. 

Uniface Property |  Physical Property Name |  Description  
---|---|---  
Background Color |  backcolor |  For more information, see [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.").  
Syntax Check in Browser |  clientsyntaxcheck |  For more information, see [Syntax Check on Browser](clientSyntaxCheck.md "Prevent the browser from sending requests to the server if the field holds syntactically incorrect data.").  
Foreground Color |  forecolor |  For more information, see Foreground Color.  
|  class:ClassName |  For more information, see [class:ClassName](dsp_class.md "The name of a class to be added to \(or removed from\) the list of classes specified by the class attribute of a bound HTML element at runtime.").  
  
**Subtopics**

  * Styling Entities and Occurrences in HTML  
When Uniface generates HTML for dynamic server pages (DSPs), it sets HTML class attributes that can be used to style the server page. 

**Related Information**  

Styling Entities and Occurrences in HTML