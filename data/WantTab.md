[📋 Table of Contents](../toc.md)

---

# WantTab

Defines whether the OCX container wants to keep Tab keystrokes. 

Attribute | Value  
---|---  
Physical Property Name| WantTab  
Property Type| boolean  
Dynamic?| False  
Default value| False  
  
## Description

Som OCX controls need the Tab character to navigate through the internal controls. 

For example, as spreadsheet control may use the Tab key to move the cursor to the next cell. If this property is disable, the Tab key will move to the next field on the form, not the next cell of the spreadsheet.

## Applies To

[OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")