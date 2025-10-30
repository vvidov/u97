[📋 Table of Contents](../toc.md)

---

# class:ClassName

The name of a class to be added to (or removed from) the list of classes specified by the class attribute of a bound HTML element at runtime. 

Attribute |  Value  
---|---  
Physical Property Name |  class:ClassName, where ClassName is a HTML class selector that can be formatted by a CSS style definition.   
Property Type |  uboolean  
Dynamic? |  Yes  
Default value |  None  
Values | 

  * trueClassName is added to the list of classes specified by the class attribute of the HTML element bound to a Uniface object. 
  * falseClassName is removed from the list of classes specified by the class attribute

## Description

The class:ClassName property enables you to change the styling of HTML elements that are bound to Uniface objects, without replacing the complete value of the class attribute. You can add or remove a class in the list, without affecting other classes. This is in contrast to the html:class property, which replaces the entire list of classes.

## Changing the Classes in the HTML Class Attribute

By its very nature, class:ClassName is a dynamic property, which can be manipulated in Proc and JavaScript. It can be set in Proc $fieldproperties for field-level DSP widgets (including the AttribtuesOnly widget) or $occproperties to set occurrence properties. 

In JavaScript, you can use the following JavaScript API functions on the uniface.Field or uniface.Occurrence object, as applicable: 

  * getProperty
  * getProperties
  * setProperty
  * setProperties
  * clearProperty
  * clearProperties

![Note icon](../images/note_icon.gif)Note: Although you can set class:ClassName in the More Properties dialog box, this is not recommended. Adding a class here makes it a static property and forces the ClassName to uppercase. To specify static classes, it is better to use the Style Class (html:class) property. 

To add a class to the HTML class attribute of an occurrence, set the property to true. For example:

     putitem/id $occproperties (MYENT), "class:selected","True"

     vOcc.setProperty("class:selected","true")

To remove a class from an element's classes (in this case a field), set it to false:

     putitem/id $fieldproperties (FLD1.MYENT), "class:selected", "false"

     vField.setProperty("class:selected","false")

To reset the class attribute to its original values, preface the class:ClassName with an exclamation mark: 

     putitem $fieldproperties (FLD1.MYENT), "!class:selected" 

     vField.setProperty("!class:selected")

## Case Sensitive Class Names

Unlike other types of properties, the ClassName is case-sensitive, although the class prefix is not. Thus, CLASS:myClass and class:myClass describe the same property, whereas class:MYCLASS and class:myclass describe different properties. 

When using putitem/id with the Proc $fieldpropertiesand $occproperties functions, you can use the /case switch to make the property (including class prefix) case sensitive. 

## Example: Styling Odd and Even Occurrences

Assume that you have a CSS in which the class names background-even and class:background-odd are used to style rows in a table. The following code adds the class for each occurrence depending on whether it is even-numbered or odd-numbered:

     ; Determine whether current occurrence number is even
    if (($curocc(<$entname>)%2) = 0)
      ;If it is, add the class background-even   
      putitem/id $occproperties("<$entname>"), "class:background-even", "true"
    else
      ;Otherwise, add the class background-odd
      putitem/id $occproperties("<$entname>"), "class:background-odd", "true"
    endif

## Applies To

All DSP widgets that support the html:class property:

  * [AttributesOnly](dsp_attributesonly.md "The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties.")

  * CommandButton

  * [Checkbox](dsp_checkbox.md "The Checkbox DSP widget represents a boolean field as check box.")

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

**Related Information**  

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$occproperties](occproperties.md "Return or set the properties of an occurrence.")

setProperty

setProperties