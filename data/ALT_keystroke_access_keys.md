[📋 Table of Contents](../toc.md)

---

# Access Keys

An access key is a key or combination of keys that, when pressed, gives focus to or activates a field or widget. Access keys help users to navigate Uniface components. Labels and some widgets support access keys.

## Access Keys on Microsoft Windows

On Microsoft Windows platforms, widgets that accept _text input_ only recognize Alt+keystroke access keys. Access keys are not case-sensitive on Microsoft Windows platforms. Entering Alt+E and Alt+e has the same effect. 

The Alt prefix serves to distinguish the access key from other text input. For example, a list box (when it has focus) uses keyboard input as a search profile. It highlights the first list item that matches the keyboard input. If an Alt+keystroke combination is used, the list box knows that the user is entering an access key and, instead of changing the value of the list box, the Alt+keystroke combination acts on the widget associated with that access key. 

The following widgets do not require an Alt+keystroke combination:

  * Radio group 

  * Command button 

  * Check box 

When these widgets have focus, they can be accessed by a single keystroke, without Alt. However, if focus is on a widget that requires an Alt combination, then Alt is required for _all_ access keys, as the widget with focus assumes that keystrokes without Alt are ordinary input. 

![Note icon](../images/note_icon.gif)Note:  This behavior is specific to Microsoft Windows operating systems, and can vary on other platforms. 

Consider a form running in Microsoft Windows: 

![Graphical content.](../images/access_keys_msw.jpg)

  * SAVEa command button using the access key S. When SAVE has focus: 

    * S fires the Detail trigger of SAVE. 

    * R or E does nothing. 

    * Alt+E changes focus to edit box EDITB. 

    * Alt+R changes focus to radio group RADIO. 

  * EDITBan edit box using the access key E. When EDITB has focus: 

    * R, E, or S inserts those characters into the text field of EDITB. 

    * Alt+R changes focus to the radio group RADIO. 

    * Alt+S changes focus to the command button SAVE, and fires the Detail trigger. 

    * Alt+E does nothing. 

  * RADIOa radio group using the access key R. The ValRep list of RADIO defines a, b, c, and E as access keys to items of the radio group. When RADIO has focus: 

    * R does nothing. 

a, b, c, or E changes the value of RADIO. When RADIO does not have focus, access keys defined in the ValRep list can only be accessed by typing an Alt+keystroke combination. 

    * E does nothing. 

    * Alt+E changes focus to edit box EDITB. 

    * Alt+S changes focus to command button SAVE, and fires the Detail trigger. 

## Widgets With the Same Access Key

E is used as an access key for both the EDITB and a RADIO item. E only accesses a radio group item when the radio group has focus. Alt+E can access RADIO, or EDITB, depending on the arrangement of the widgets on the form. Alt+E accesses the last widget encountered on the form, searching from left to right, top to bottom. 

The form can be rearranged to make Alt+E access RADIO instead of EDITB. 

![Graphical content.](../images/access_keys_msw_a.jpg)

**Related Information**  

Keyboard Support on Microsoft Windows

Reserved Keys on Microsoft Windows

Keyboard Shortcuts for Menu Items