[📋 Table of Contents](../toc.md)

---

# Minimum Value

Minimum value allowed for the spin button widget

## Description

This value is not mapped to the widget property. Instead, it is combined with the Maximum value, and set in the ValRep list as a as Minimum:Maximum value. 

For example, you can change the minimum and maximum values of a spin button widget in Proc as follows:

     ; set the minimum and maximum values to -16 and +16:
    $valrep(NUMFLD)="-15:15" 

The  Increment Value determines the intervening points in the ValRep. 

## Applies To

Spin Button

**Related Information**  

[Maximum Value](Maximum.md "Maximum value allowed for the widget")

[Increment Value](Increment_IncrementValue.md "Amount by which the value in the spin button is increased each time it is clicked.")