[📋 Table of Contents](../toc.md)

---

# ForceImePos

Set the position of the IME composition window for the multiline edit box when its font height is larger than the widget height. 

ForceImePos=Default | Field | Outside

## Arguments

  * Defaultno behavior changed. 

  * Fielddisplay IME window at the beginning of the field. 

  * Outsidedisplay IME window outside the field. 

Default value:  |  Default  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
  
## Description

When you enter an Asian character, an IME (Input Method Editor) window is provided to enter keystrokes and select a character from the candidate list. The position of the IME window is determined by the current caret position and controlled by the Microsoft Windows system. Normally the IME window is displayed right on the field with a dotted underline where you enter the string. 

However, in the case of a multiline Edit Box widget in which the font height is larger than the control height, the IME window is displayed at the strange position, sometimes at the outside of the field and sometimes somewhere on top of the field. This is a Microsoft Windows control problem. 

Use the ForceImePos setting to set the position of the IME window only if you encounter this problem.

    [UPI]
    forceimepos=Field