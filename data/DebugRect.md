[📋 Table of Contents](../toc.md)

---

# Debug Rectangle

Enables you to check whether label text fits on the form. 

Attribute | Value  
---|---  
Physical Property Name| DebugRect  
Property Type| boolean  
Dynamic?| Yes  
Default value| False  
  
This is an error logging property. 

If set to True, the transcript window will show the following message if there is not enough room to paint the label:

LabelText LabelText is Integer pixels too big. Form FormName.

You can use this option if you need to translate a form to another language and you need to see whether all the text fits in the labels on the form.

## Applies To

Label