[📋 Table of Contents](../toc.md)

---

# AsynchGui

Improve form appearance for applications using widgets with large ValRep lists.

AsynchGui=0 | 1 |2

Default value:  |  0  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
Tab and Property in Setup utility:  |  Advanced: Async GUI  
  
## Arguments

Value |  Setup  |  Description  
---|---|---  
0 |  Off |  Neither message yielding or flushing is enabled  
1 |  Standard |  Message yielding  
2 |  Flush |  Message flushing  
  
## Description

When set to Standard or Flush, the AsynchGui setting improves form appearance for applications using widgets with large ValRep lists, such as the tree widget list view. The default value is Off.

In some situations, it is necessary to flush the message queue (rather than just doing a yield) at the end of a form update. 

Be aware of the following side effects:

  * The application performance might be adversely affected, because forms are repainted more often.

  * Automated testing might fail, for example, when you use tools such as QA Run. 

  * In rare cases, painting a form might leave gray areas; these can be removed by resizing the form or clicking on the form.

  * The behavior of the Field Gets Focus trigger and the Value Changed trigger in tab forms might be influenced.

  * A popup form that has its Auto Close property set to True, cannot be activated when AsynchGui is 2 (Flush).

![Note icon](../images/note_icon.gif)Note: It is highly recommended that you test your application for these side effects when you enable AsynchGui.

**Related Information**  

Popup Window