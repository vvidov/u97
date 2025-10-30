[📋 Table of Contents](../toc.md)

---

# OK Button (Mobile)

Displays an OK button in the task bar of a mobile device, instead of an X.

Attribute |  Value  
---|---  
Physical Property Name| okbutton  
Property Type| uboolean  
Dynamic?| Yes  
Default value| False  
  
## Description

When this property is set to False, the task bar of a mobile device contains an X button in the right-hand corner. Tapping this button minimizes the application.

Figure 1. Minimize Button  
![Graphical content.](../images/xButton.gif)

Setting this property to True replaces the X button with an OK button. Tapping this button saves all the changes made and exits the application. This behavior makes it suitable for applications that contain only one or two screens. 

Figure 2. OK Button  
![Graphical content.](../images/okButton.gif)