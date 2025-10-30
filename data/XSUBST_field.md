[📋 Table of Contents](../toc.md)

---

#  <x-subst type="WidgetType">

XHTML placeholder for the USP widget and field data that will be generated in the HTML sent to the browser.

<x-subst {type="WidgetType"}  
                      name="Field.Entity.Model{.OccurrenceNumber}"  
                    {x-id="1" | "0" }  
                    {x-for="1" | "0"}  
                    {width=Width}  
                    {offset=Offset}  
                    {OtherAttributes}> InitialHTMLValue   
</x-subst>

## Attributes

  * typetype of USP widget; for valid values, see Field Types. If omitted, type="value" is assumed.

  * namefully-qualified and capitalized Uniface field name. In the generated XHTML, the associated occurrence number, if applicable, is appended to this value. This which allows Uniface to set the current occurrence when a widget is selected.

  * x-idplaceholder for a generated XHTML id attribute. The value determines whether webgen generates the id attribute: 1 = generate, 0 = do not generate. For more information, see x-id.

  * x-forplaceholder for a generated XHTML for attribute. Applicable only for type="label" and type="radio". The value determines whether webgen generates the for attribute: 1 = generate, 0 = do not generate. For more information, see x-for.

  * widthrequired width in characters for displaying the field. If specified, _Width_ should be greater than zero.

  * offsetfor type="radio", the number of spaces from the beginning of the line where a radio group appears. If specified, Offset should be greater than or equal to zero.

  * OtherAttributeslist of other XHTML attributes.

  * InitialHTMLValueinitial XHTML representation of the field.

## Field Types

Table 1. XSubst Widget Types Type |  Corresponding USP Widget  
---|---  
checkbox |  [Checkbox](Check_Box_HTML_control.md "Widget for a Boolean field in a static server pages, which enables the user to switch between true and false by clicking the checkbox.")  
fileupload |  [FileUpload](FileUpload_HTML_control.md "USP widget that enables the user to select a file to be submitted to the server.")  
html |  [Raw HTML](Raw_HTML_control.md "USP widget for defining HTML elements such as frames and paragraphs, and to define dynamic behavior in scripting.")  
image |  [Image](Image_HTML_control.md "USP widget that displays an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.")  
hyperlink |  [Hyperlink](Hyperlink_HTML_control.md "USP widget for a text hyperlink. \(To use an image as a hyperlink, use the Image USP widget.\)")  
radio |  [RadioButton](Radio_Button_HTML_control.md "USP widget that displays a set of mutually exclusive choices, each of which is a radio button.")  
select |  If Size=1: [Menu](Menu_HTML_control.md "USP widget that displays the field as a drop-down list of possible values, of which one or more can be selected.") If Size>1: [List](List_HTML_control.md "USP widget that displays the field as a list of possible values, of which one or more can be selected.")  
button |  [Button](Button_HTML_control.md "USP widget that enables the user to submit data or send instructions to the server by clicking a button.")  
text |  [Text](Text_HTML_control.md "USP widget for a displaying and editing a single-line text field.")  
textarea |  [TextArea](TextArea_HTML_control.md "USP widget for displaying and editing a multi-line text field.")  
value |  [Picture](Picture_HTML_control.md "USP widget that displays an image located in a directory defined at runtime, based on assignment settings.")  
label |  A label  
  
## Description

When you copy or insert Uniface objects into static server pages, Uniface generates <x-subst> elements for all selected fields. Each <x-subst> element contains a field substitute reflecting the initial value of the Uniface field. 

When webgen encounters this tag, it tries to perform a field substitution:

  * If the <x-subst> syntax is incorrect, no output is generated. This affects the value of $status. 

  * If the <x-subst> element contains more than one instance of the same attribute, only one instance is chosen by Uniface; you cannot predict which instance is used. In the following example, Uniface can substitute either F1 or F2: 

<x-subst type="text" name=F1 name=F2>

  * Except for type=value, if the field specified by the name attribute has data type Image, the substitute is omitted. 

## x-id

The x-id attribute is used to determine whether webgen generates an id attribute for the field, based on the field's name. 

The default value is determined by the $WEBGEN_X_ID_DEFAULT setting in the application's assignment file. If the setting is not present, the default value is 0, so webgen does generate the id attribute. 

When webgen encounters a <xsubst type="FieldType"> definition, it applies the following rules when generating an id attribute:

  * If an id attribute is specified in OtherAttributes, it takes precedence over x-id. webgen will use this value for the id rather than generating its own ID based on the field name.

  * If x-id is specified in the USP layout, it overrides the default value of x-id.

  * If x-id is omitted from the USP layout, the default value specified by the $WEBGEN_X_ID_DEFAULT is used. 

  * If $WEBGEN_X_ID_DEFAULT is not defined in the application assignment file, the id attribute is not generated.

  * If x-id="0", no id is generated.

  * If x-id="1", an id attribute is generated that is based on the value of the name attribute. 

The generated ID will have the same value as the name attribute, optionally extended by the server page instance name. For radio groups, each ValRep pair will result in an element with its own ID that starts with a sequence number. The format of the generated id attribute is thus:

id="{ESequenceNumber.}FieldName.EntityName.ModelName{.OccurrenceNumber}{.InstanceName}"

If you want the id to include the USP instance name as suffix to the ID, set the assignment setting $WEBGEN_X_ID_INSNAME=true.

For more information, see [Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md "The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.").

##  x-for

The x-for attribute is used to determine whether webgen generates a for attribute for an attached label, based on its name attribute of its associated field. 

The default value is determined by the $WEBGEN_X_FOR_DEFAULT setting in the application's assignment file. If the setting is not present, the default value is 0, so webgen does generate the for attribute. 

When webgen encounters an <x-subst> definition for a label or radio group, it applies the following rules when generating a for attribute:

  * If a for attribute is specified in OtherAttributes, it takes precedence over x-for. webgen will use this value for the for rather than generating its own for attribute. 

  * If x-for is specified in the USP layout, it overrides the default value of x-for.

  * If x-for is omitted from the USP layout, the default value specified by the $WEBGEN_X_FOR_DEFAULT is used. 

  * If $WEBGEN_X_FOR_DEFAULT is not defined in the application assignment file, the for attribute is not generated.

  * If x-for="0", the for attribute is not generated.

  * If x-for="1", a label element with a for attribute is generated.

The value of the generated for attribute is the same as id attribute of the attached field (for labels) or the radio button (for radio groups).

For more information, see [RadioButton](Radio_Button_HTML_control.md "USP widget that displays a set of mutually exclusive choices, each of which is a radio button.").

## Example: Generated ID

Given a static server page called MYUSP, if the $WEBGEN_X_ID_INSNAME setting is true, the following <x-subst> definition:

     <x-subst type="text" x-id="1" name="NAME.ENTITYA.MODELA"> /*  {some content here}*/ </x-subst>

could result in the following generated XHTML:

     <input id="NAME.ENTITYA.MODELA.1.MYUSP_1" type="text" name="NAME.ENTITYA.MODELA.1" value=""/>

**Related Information**  

[Layout of Static Server Pages](HTML_Source_Editor.md "Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance.")

[Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")

[Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md "The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.")

[webgen](webgen.md "Generate an XHTML document from the layout definition and the component definition of a static server page.")

[$WEBGEN_X_ID_DEFAULT](WEBGEN_X_ID_DEFAULT.md "Determines the default value of the x-id placeholder attribute for fields in static server pages.")

[$WEBGEN_X_ID_INSNAME](WEBGEN_X_ID_INSNAME.md "Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute.")

[$WEBGEN_X_FOR_DEFAULT](WEBGEN_X_FOR_DEFAULT.md "Determines the default value of the x-for placeholder attribute for attached labels in static server pages.")