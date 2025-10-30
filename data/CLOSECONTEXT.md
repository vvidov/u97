[📋 Table of Contents](../toc.md)

---

# CloseContext

Controls whether the Close caption button works only within the context of the form component of which it is part. 

CloseContext=on | off

## Arguments

  * onthe Close caption button of an inactive form component, such as a parent form of a modal form, is disabled and cannot be used to close either the parent form or the child form. The active modal child form can be closed only by its own Close caption button.

  * offpressing the Close caption button of any form causes the form that has focus to be closed.

Default value:  |  on  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
  
## Description

In tab pages, the form components that implement the tab pages do not have Close caption buttons. Only the parent, the form component that contains the tab widget, has a Close caption button. If CloseContext is set to on, the Close caption button always invokes a quit request on the parent form, irrespective of whether the tab or the parent form has focus. If CloseContext is set to off, clicking the Close caption button invokes a quit request on the form that has focus.

**Related Information**  

Tab