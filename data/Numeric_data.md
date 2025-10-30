[📋 Table of Contents](../toc.md)

---

# Extracting Values From Numeric Data

When you are working with data stored as a Numeric or Float value, you can extract information such as the integer part or the fractional part of a value. This extraction is done with a numeric extraction parameter. 

The format for using numeric extraction is: 

Source[Parameter]

Table 1. Numeric Extraction Parameters Parameter  |  Result  
---|---  
trunc |  Truncates the number to the integer part of the value.   
fraction |  Extracts the value after the decimal, the fractional part of the value.   
round |  Rounds the value rounded specified number of units.   
round,n |  If n < 0, round to n positions left of the decimal point and if n > 0, round to n positions right of the decimal point.   
round,0 |  If a numeric value has been declared with the fixed number of decimal digits after the decimal point, explicitly set to zero (that is, the number is an integer), Uniface will not round the value. This preserves integer arithmetic.   
I |  Integer part of the value, same as trunc.   
F |  Fractional part of the value, same as fraction.   
R |  Value rounded to the units position, same as round.   
  
The examples in the table show how to use the numeric extraction facilities: 

Table 2. Numeric Extraction Examples Data  |  Extraction Statement  |  Meaning  |  Result   
---|---|---|---  
vNum = 123.76 |  vFraction = vNum[fraction] |  Extract the fractional value  |  0.76   
vTruncated = vNum[trunc] |  Extract the truncated value (the integer)  |  123   
vRounded = vNum[trunc] + .11 |  Extract the truncated value and add 0.11  |  123.11   
vNum = 1897.7652 |  vRounded = vNum[round] |  Round the value to the decimal point |  1898   
vRounded = vNum[round,-2] |  Round the value to 2 digits before the decimal point |  1900   
vRounded = vNum[round,2] |  Round the value to 2 digits after the decimal point |  1897.77