[📋 Table of Contents](../toc.md)

---

# Acceleration

Rate at which the value of the spin button is incremented, expressed as a percentage.

Attribute | Value  
---|---  
Physical Property Name| accel  
Property Type| Integer  
Dynamic?| Yes  
Default value| 5  
  
## Description

To disable acceleration, specify zero (0).

Every time the repeat interval defined by the Repeat property elapses, it is shortened by the percentage specified until the maximum repeat rate (about 20 repetitions per second) is reached. 

After that, every time the repeat interval elapses, the Increment Value is incremented by the percentage specified. 

## Applies To

Spin Button

**Related Information**  

Repeat

Increment Value