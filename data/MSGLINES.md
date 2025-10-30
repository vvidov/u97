[📋 Table of Contents](../toc.md)

---

# MsgLines

The number of messages remembered by the message (status) line. 

MsgLines= Number

Default value:  |  50  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
Data type: |  DWORD (for mobile)   
Tab and Property in Setup utility:  |  Miscellaneous: Message Lines  
  
## Arguments

Number allowed values are 5 through 100 , or 0 (Windows Mobile only) 

## Windows Mobile

On Windows Mobile, you can set MsgLines to 0 to hide the status line. It does not actually disappear, but it is obscured by the forms of the application. This is useful in a mobile application because the status line is of minimal importance and occupies valuable screen area.