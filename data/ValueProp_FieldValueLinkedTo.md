[📋 Table of Contents](../toc.md)

---

# Field Value Linked To

OCX control property to hold the value of the field. 

Attribute | Value  
---|---  
Physical Property Name| ValueProp  
Property Type| choice  
Dynamic?| No  
Default value| depends on what is supported by the OCX  
Value | Representation | Description  
---|---|---  
| Value|   
| Text|   
| Caption|   
  
## Description

One OCX property can be mapped to the field value. Changing the field value in Proc automatically sets the OCX property and the other way around. For information about the properties of the OCX control, refer to its technical documentation.

The property you specify is updated whenever the value of the Uniface field changes, or the other way around.

## Applies To

[OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")