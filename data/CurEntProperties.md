[📋 Table of Contents](../toc.md)

---

# $CurEntProperties

Sets properties for an inner entity within the current occurrence of its parent entity. 

$CurEntProperties( Entity)

$CurEntProperties (Entity) = Properties

## Arguments

  * Entityentity name; optional; can be a literal name, a string, a variable, function, parameter, or indirect reference to a field containing the name. It can optionally contain a qualified model name (for example, MYENT.MYMODEL). 

  * Propertiesstring or variable containing a Uniface list of desired properties and their corresponding values, in the format: 

Property= Value { ;Propertyn = Valuen} 

## Return Values

  * Empty string ("") if an error occurred, or if the default properties have not been changed. 

![Note icon](../images/note_icon.gif)Note:  If an error occurs, $procerror does not return a value to indicate the exact error. For example, if Entity does not exist on the form, you will receive a compiler warning, but not a runtime error. 

  * Associative list containing the widget properties that have been changed from the default widget properties for the current occurrence. Widget properties can be changed declaratively, or by the $CurEntProperties function itself.

## Use

Allowed in all Uniface component types.

## Description

The $CurEntProperties function enables you to address the properties of an inner entity within a specific occurrence. The properties that can be addressed by $CurEntProperties depend on the target presentation platform, the component type, and the widget (if there is one).

Properties of the following widgets are supported:

  * In Form components: default entity widget and Grid widget. For more information, see Default Entity Widget and Grid.

  * In Dynamic Server Page components: default entity widget. For more information, see Entity and Occurrence Properties in Dynamic Server Pages.

![Note icon](../images/note_icon.gif)Note: There is no entity widget available for Static Server Pages and character-based components. In this case, properties set with $CurEntProperties are ignored.

For each property, Uniface looks for it in the property string returned by $CurEntProperties. If the property is not there, it is sought in the declarative properties, and finally in the .ini properties.

$CurEntProperties returns only properties that have been explicitly set, either by a previous Proc function, or declaratively in the Development Environment. 

Each time that a component is restarted, these properties are reset to the compiled values, which are the default properties, plus the properties set for the entity declaratively. In form components that have the Keep Data in Memory property selected, these properties are not reset. 

## Example: Setting Entity Colors

The following example demonstrates the effect of setting entity properties using the $EntityProperties and $CurEntProperties. In this case, an outer entity BOOK has an inner entity AUTHOR.

     setocc "BOOK", 2 ![Reference to callout number 1](../images/zzCallout1.png)
    $EntityProperties("BOOK") = "backcolor=pink"     ![Reference to callout number 2](../images/zzCallout2.png)
    $CurEntProperties("AUTHOR") = "backcolor=lightgreen"    ![Reference to callout number 3](../images/zzCallout3.png)

![Callout number 1](../images/zzCallout1.png)|  Make the second occurrence of BOOK the current occurrence.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Set the color of all BOOK entities.  
![Callout number 3](../images/zzCallout3.png)|  Set the color of the AUTHOR entity in the current occurrence to a different color  
  
Figure 1. Result  
![Inner entity of second occurrence is green](../images/settingEntityProperties2.png)

Table 1. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

Controlling the Appearance of an Application

Presentation Properties

Entity Widget Properties

$entityproperties