[📋 Table of Contents](../toc.md)

---

# Widget Properties for Dynamic Server Pages

DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.

Each widget supports a number of properties, which fall into the following categories:

  * Cascading Style Sheet (CSS) propertiesthe allowable values of these properties are defined in the specification of CSS. 

To prevent conflicts with the names of Uniface properties, the physical names of style widget properties are prefixed with style:, for example style:color=red. 

  * HTML propertieseach widget has a set of supported HTML properties, that are mapped to HTML attributes; the allowable values are defined in the HTML specification. 

HTML properties are prefixed with html:, for example, html:size=10. 

For most widgets, if an HTML attribute is specified that is not supported by the widget, Uniface ignores it and does not convert it to an HTML attribute. 

  * Custom HTML attributesfor selected widgets, Uniface supports any syntactically valid HTML attribute name when specified as html:AttributeName. These are converted to HTML attributes and the browser determines how they are handled. 

![Note icon](../images/note_icon.gif)Note: Avoid using special characters such as @, #, or quote marks in attribute names, as these may be treated differently, depending on the browser.

  * Uniface propertiessome Uniface style-related properties and syntax attributes are supported. They are mapped to the corresponding CSS and HTML properties. HID, YDI, NDI, YED, NED, and DIM are supported; YPR and NPR are not supported. 

At runtime, Uniface uses these properties to generate the XHTML used to present the server page in the client browser. The properties are converted to attributes in the XHTML, and are merged with and static properties already defined in cascading style sheets (CSS) and the layout.

The initial values of the widget properties can be set in Proc using the following commands: 

  * For fields: $properties and $fieldproperties
  * For entities: $entityproperties and $curentproperties
  * For occurrences: $occproperties

(For field-level widgets, properties can also be set declaratively using the Define Properties dialog.)

Once the DSP is loaded, the values of these properties can be dynamically changed in the browser using JavaScript API functions. For more information, see APIs: JavaScript.

![Tip icon](../images/tip_icon.jpg)Tip: In Dynamic Server Pages it is often preferable to change the values of widget properties using JavaScript rather than Proc.

## Example: Manipulating HTML Properties

Assume that you have a style sheet with the following rule:

     data-isodd]
    {
       background-color: blue;
    }

![Note icon](../images/note_icon.gif)Note: data-isodd is a custom HTML property, but the principal is the same for supported HTML properties.

In Proc, you can apply the attribute data-isodd to an occurrence widget:

     putitem/id $occproperties("ORDERLINE", "html:data-isodd", "true") 

At runtime, the element that is bound to the current ORDERLINE gets an additional attribute data-isodd="true", and is colored blue. 

You can dynamically undo this change using the JavaScript API: 

     uniface.getEntity('ORDERLINE').getOccurrence(0).clearProperty("html:data-isodd")

## DSP Widget Properties

Table 1. Background Properties . 

These properties control the appearance and behavior of background colors and images.

Logical Property | Physical Property  | W3C Description  
---|---|---  
Background Image Scrolls | style:background-attachment |   
Background Color | style:background-color |   
Background Image URL | style:background-image | background-image  
Background Image Position | style:background-position |   
Background Image Tile | style:background-repeat |   
  
Table 2. Uniface Properties . 

Most of these properties represent Uniface properties that have no equivalent in HTML or CSS, or which are used when a from is converted to a DSP. 

Uniface Property |  Physical Property Name |  Description |  Default Value  
---|---|---|---  
StaticText Widget |  RawHTML Widget |  FlatButton Widget  
Background Color |  backcolor |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  none |  none |  none  
Syntax Check on Browser |  clientsyntaxcheck |  [Syntax Check on Browser](clientSyntaxCheck.md "Prevent the browser from sending requests to the server if the field holds syntactically incorrect data.") |  none |  none |  none  
Foreground Color |  forecolor |  Foreground Color |  none |  none |  none  
HTML Text |  rawhtml |  Raw HTML |  False |  True |  False  
|  class: ClassName |  class:ClassName |  none |  none |  none  
  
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
  
Table 6. HTML Properties  Logical Property |  Physical Property  |  W3C Description  
---|---|---  
Access Key |  html:accesskey |  accesskey  
Style Class |  html:class |  class  
Disable the Widget |  html:disabled |  disabled  
Read Only |  html:readonly |  readonly  
Tab Index |  html:tabindex |  tabindex  
Tool Tip Text |  html:title |  title  
  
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
  
Table 8. List Properties . 

These properties determine the appearance of lists.

Logical Property | Physical Property  | W3C Description  
---|---|---  
List Style Image | style:list-style-image |   
List Style Position | style:list-style-position |   
List Style Type | style:list-style-type |   
  
Table 9. NLS Properties . 

These properties determine the direction of the text and of embeddings and overrides for the Unicode bidirectional algorithm.

Logical Property | Physical Property  | W3C Description | Limitations  
---|---|---|---  
Direction | style:direction |  | DropdownList, DatePicker: rtl not supported  
Unicode Bidirectional Behavior | style:Unicode-bidi |  |   
  
Table 10. Text Properties . 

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
  
Table 12. Uniface Properties . 

Most of these properties represent Uniface properties that have no equivalent in HTML or CSS, or which are used when a from is converted to a DSP. 

Uniface Property |  Physical Property Name |  Description |  Default Value  
---|---|---|---  
StaticText Widget |  RawHTML Widget |  FlatButton Widget  
Background Color |  backcolor |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  none |  none |  none  
Syntax Check on Browser |  clientsyntaxcheck |  [Syntax Check on Browser](clientSyntaxCheck.md "Prevent the browser from sending requests to the server if the field holds syntactically incorrect data.") |  none |  none |  none  
Foreground Color |  forecolor |  Foreground Color |  none |  none |  none  
HTML Text |  rawhtml |  Raw HTML |  False |  True |  False  
|  class: ClassName |  class:ClassName |  none |  none |  none  
  
**Proc**  

[$properties](properties.md "Return or set the current widget properties of a field.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")

[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.")

[$occproperties](occproperties.md "Return or set the properties of an occurrence.")

**JavaScript**  

getProperty

getProperties

setProperty

setProperties

clearProperty

clearProperties

**Related Information**  

Widgets

Widget Properties

Setting Widget Properties

APIs: JavaScript