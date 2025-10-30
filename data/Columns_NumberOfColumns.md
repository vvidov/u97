[📋 Table of Contents](../toc.md)

---

# Number of Columns

Number of columns used to display the options in the radio group. 

Attribute | Value  
---|---  
Physical Property Name| Columns  
Property Type| Number  
Dynamic?| Yes  
Default value| 1  
  
## Description

If you specify too few rows or columns to accommodate the number of values and representations defined, and there is sufficient space, Uniface calculates the number of rows and columns needed to fit everything in. 

In forms, if there is insufficient space, Uniface draws the buttons overlapping one another. In dynamic server pages, it claims as much space as needed.

Columns  |  Rows  |  Appearance   
---|---|---  
Empty or 0  |  Empty or 0  |  One column is used.   
Empty or 0  |  >0  |  Number of Rows is used.   
>0  |  Empty or 0  |  Number of Columns is used.   
>0  |  >0  |  Number of Columns is used.   
  
## Applies to

Radio Group

RadioGroup