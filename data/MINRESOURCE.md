[📋 Table of Contents](../toc.md)

---

# MinResource

The percentage of system resources that Uniface should try to leave available to other applications. 

MinResource=Percentage

Default value:  |  70  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
Tab and Property in Setup utility:  |  Advanced: Minimum Resource Level  
  
## Arguments

Percentageany value between 10 and 90

## Description

The resources referred to are in the data segment of the USER module. When this percentage is reached, Uniface releases some resources before it allocates new ones; note that components are minimized automatically.