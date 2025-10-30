[📋 Table of Contents](../toc.md)

---

# Fire Value Changed On

OCX control events that fires the Value Changed trigger. 

Attribute | Value  
---|---  
Physical Property Name| ChangeEvent  
Property Type| string  
Dynamic?| Yes  
Default value| none  
  
## Description

If an OCX event occurs and the widget does not have focus, it first requests focus, then fires the Value Changed trigger when it gets focus. It is recommended that you filter out any focus-related events and frequent low-level events by means of the [Fire Detail Trigger On](Acceptevent_FireDetailTriggerOn.md "OCX control event that fires the Detail trigger.") property. 

## Applies To

OCX Container