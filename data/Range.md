[📋 Table of Contents](../toc.md)

---

# Range

Range of values displayed by the widget.

Attribute | Value  
---|---  
Physical Property Name| Range  
Property Type| range  
Dynamic?| Yes  
Default value| 100  
  
## Description

The value of Range must be an integer from 1 to 65534, inclusive. If no value is given, the range defaults to 100.

You can specify a range or sub-ranges in the following ways:

  * Enter a single value for one extreme of the scale, click New and enter another single value for the other extreme of the scale. 

  * Enter a pair of values, separated by a colon (:) to specify a range From:To, for the extremes of the scale or of a sub-range. For each pair of From:To values, you can specify a color from the standard color code table. 

If you specify several pairs of such values, the overall range of the entire scale is determined by the least of the From values and the greatest of the To values. 

  * If you enter a mix of single values and pairs of values, the overall range of the entire scale is determined by the smallest of the single values and From values, and the greatest of the single values and To values. 

For each range or sub-range you define, you can specify a Uniface index Color to use as the color of the rim.

## Applies To

[Meter](Meter.md "The meter widget displays the value of a field by representing the value as the hand of a gauge for which there is a predefined range of values marked around the outer edge.")