[📋 Table of Contents](../toc.md)

---

# UGETNAME_NoApplicationName

Determines whether ugetname adds the application name to the return value.

UGETNAME_NoApplicationName=0 | 1

Default value:  |  0  
---|---  
File section: |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
  
## Description

![Note icon](../images/note_icon.gif)Note: Use this setting only if you expect ugetname to return the name of the object without the application name.

By default, the application name is appended to the result returned by ugetname. However, some versions of Uniface 9 did not return the application name. If your 3GL application relies on this incompatible behavior, you can use this switch to ensure that it works as you expect it to.

    [upi]
    UGETNAME_NoApplicationName=1

**Related Information**  

[ugetname](UGETNAME.md "Return the name of the Windows object associated with a window handle.")