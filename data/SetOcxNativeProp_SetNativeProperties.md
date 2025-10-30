[📋 Table of Contents](../toc.md)

---

# Set Native Properties

Indicates whether native OCX properties can be modified in Proc using $fieldproperties. 

Attribute | Value  
---|---  
Physical Property Name| SetOcxNativeProp  
Property Type| choice  
Dynamic?| No  
Default value| On Creation Time Only  
Value | Description  
---|---  
On Creation Time Only| Disable modification of native OCX properties in Proc  
On Each Property Modification| Enable the modification of native OCX properties in Proc  
  
## Description

Both the dynamic properties of the OCX container widget and the native properties of the OCX control can be set in Proc using $fieldproperties. The properties of the OCX container widget are recognized by Uniface and passed to the widget. The other properties are passed to the OCX control.

During development, the static set of native attributes of the OCX control are stored in the form component. This set is sent to the OCX control after instantiation (and after each property modification, if this property is set to On Each Property Modification).

If this property is set to On Creation Time Only, you can use Proc to set the autostart property as follows: 

    $fieldproperties("MY_OCX_FIELD.MY_ENTITY") = "autostart=true"

## Applies To

[OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")