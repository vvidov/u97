[📋 Table of Contents](../toc.md)

---

# Alignment

Specify the alignment of a check box in character mode

Attribute | Value  
---|---  
Physical Property Name| Alignment  
Property Type| choice  
Dynamic?| No  
Default value| right  
Value | Description  
---|---  
left| Align the check box to the left  
right| Align the check box to the right  
  
## Description

The alignment property only takes effect if the decoration property is off. 

In character mode, the check box widget occupies two characters. The alignment determines which if these characters is used to position the check box.

## Example: Alignment

    [widgets]
    checkbox=ucheckbox(decoration=off;alignment=left)

**Related Information**  

Decoration