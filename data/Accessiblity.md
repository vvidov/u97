[📋 Table of Contents](../toc.md)

---

# Accessibility

Causes Uniface applications to return a technical name for supported field widgets. This can be used by testing tools to enable automated testing.

Accessibility= TestMode

Default value:  |  None. Returns an empty string.   
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
  
## Arguments

Value |  Description  
---|---  
TestMode |  When queried by an MSAA client, returns a unique technical name for the field widget , in the form:  FieldName.EntityName.ModelName.OccurrenceIndex where OccurrenceIndex is the number of the visible occurrence in multi-occurrence list.  For example: NAME.PERSON.ORG.3  
  
## Description

Microsoft provides an API for Microsoft Active Accessibility (MSAA) that provides methods for exposing information about user interface elements in Windows applications. Although primarily intended for software that makes computers accessible to people with impairments, it is also used by testing tools to provide handles for automated testing.

When this setting is present, the name that Uniface returns for supported widgets can be accessed by the get_accName method provide by the IAccessible interface. For more information, consult the Microsoft documentation at <).aspx>.

![Important icon](../images/caution_icon.jpg)Important: 

Uniface supports MSAA for testing purposes only, and only for supported widgets. Currently, these are the Edit Box, Check Box, and Windows Command Button. Other widgets may return a technical name, but this name is subject to change.

The technical names returned are not appropriate for screen readers and other accessibility tools.