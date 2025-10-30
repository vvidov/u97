[📋 Table of Contents](../toc.md)

---

# Define Field Property Updates

Define global updates for the properties of fields in a model. 

Select the check box for the properties you want to update and specify the changes. If you select an item and leave the adjacent field empty, all instances of that property will be cleared when applied.

Click OK to update the properties. Updates are applied to all entities currently retrieved in the Global Updates form. 

![Caution icon](../images/caution_icon.jpg)Caution:

Exercise great care in modifying multiple objects. Changes you make can significantly alter the behavior of your application. lso, any data constraints that normally apply to parameters are not checked when performing global updates. Therefore, perform global updates only if you are an expert user.

## Fields

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Characteristics](UFLD_INDB_Characteristics.md "Type of field, which determines Uniface behavior for the field and its contents")

  * Data Type

  * [Classification](UHINTERFACE_Classification.md "Interface definition for a component field, component variable, or operation parameter with Data Type Handle or XMLStream")

  * Interface

    * Field Interface Type

    * [Field Interface Template](TPLINTF_FieldInterfaceTemplate.md "Field interface template to use for the field")

    * Field Interface Shorthand

  * Syntax

    * Field Syntax Type

    * [Field Syntax Template](TPLSYN_FieldSyntaxTemplate.md "Field syntax template to use for the field")

    * Field Syntax Shorthand

  * Layout

    * Field Layout Type

    * Field Layout Shorthand

    * [Field Layout Template](TPLLAY_FieldLayoutTemplate.md "Field layout template to use for the field or variable.")

  * Label

  * Pop-up Menu

  * [Initial Value](INITVALUE_InitialValue.md "Value that should be displayed in this field at runtime; can be a default for the user or the actual field value.")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

  * C/S Widget

    * Widget Type: Forms and Reports (C/S)

    * Properties List

    * ValRep List

  * DSP Widget

    * Widget Type: DSP

    * Properties List

    * ValRep List

  * HTML Control

    * [Widget Type: USP](HTML_CTRLTYPE_HTMLControl.md "Widget used for the field in static server pages \(USPs\).")

    * [Properties List](USPWidgetProperties.md "Specify the new property definitions to be included in a global update request for the associated USP widget. The properties are only included in the global update request if the adjacent check box is also selected.")

## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")