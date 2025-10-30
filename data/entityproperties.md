[📋 Table of Contents](../toc.md)

---

# $entityproperties

Return or set the current widget properties of an entity. 

$entityproperties(Entity)

$entityproperties(Entity) = Properties

## Parameters

  * Entityentity name; optional; can be a literal name, a string, a variable, function, parameter, or indirect reference to a field containing the name. It can optionally contain a qualified model name (for example, MYENT.MYMODEL). 

  * Propertiesstring or variable containing a Uniface list of desired properties and their corresponding values, in the format:

Property = Value {;Propertyn = Valuen}

## Return Values

  * Empty string ("") if an error occurred or if the default properties have not been changed.

![Note icon](../images/note_icon.gif)Note:  If an error occurs, $procerror does not return a value to indicate the exact error. For example, if Entity does not exist in the component, you will receive a compiler warning, but not a runtime error.

  * Associative list containing the widget properties that have been changed from the default widget properties for the specified entity. Widget properties can be changed declaratively, or by the $entityproperties function itself.

## Use

Allowed in form, report, and dynamic server page components. 

## Description

The $EntityProperties function enables you to control the appearance of all occurrences of the current entity at runtime. The entity properties that can be addressed by $EntityProperties depend on the target presentation platform, the component type, and the widget (if there is one). 

Properties of the following widgets are supported:

  * In Form components: default entity widget and Grid widget. For more information, see Default Entity Widget and Grid.

  * In Dynamic Server Page components: default entity widget. For more information, see Entity and Occurrence Properties in Dynamic Server Pages.

![Note icon](../images/note_icon.gif)Note: Entity properties cannot be set in Static Server Pages. In this case, properties set with $EntityProperties are ignored.

For each property, Uniface looks for it in the property string returned by $EntityProperties. If the property is not there, it is sought in the declarative properties, and finally in the .ini properties.

$EntityProperties returns only properties that have been explicitly set, either by a previous Proc function, or declaratively in the Development Environment. 

Each time that a component is restarted, these properties are reset to the compiled values, which are the default properties, plus the properties set for the entity declaratively. In form components that have the Keep Data in Memory property selected, these properties are not reset. 

## Example: Setting Grid Widget Properties

The following statement turns row headers and numbering off and makes field borders visible around each cell in the grid widget.

     ;Execute trigger
    ...
    $entityproperties = "RowHeadersVisible= F;RowNumbering = F;FieldBorders = T"
    edit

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

**Related Information**  

Entity Widget Properties

[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.")