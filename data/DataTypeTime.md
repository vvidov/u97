[📋 Table of Contents](../toc.md)

---

# time

Uniface data type specifying a sequence of numbers representing a time, in the format hhnnss.

time ParameterName : Direction

time VariableSpec

## Use

Use in params and variables blocks to define the data type of a parameter or variable. The data type can be selected when defining fields, global variables, and component variables.

## Description

The $clock Proc function can be used to convert data to the time data type. 

    params
       time pTimeStamp : IN
       lineartime pElapsedTime : OUT
    endparams
    
    pElapsedTime = $clock-pTimeStamp

**Related Information**  

Data Handling in Proc

Date and Time Data

Packing Codes for Date and Time Data