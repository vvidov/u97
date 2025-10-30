[📋 Table of Contents](../toc.md)

---

# Hot Keys on Windows CE Devices

Mobile devices have programmable buttons and keys, known to developers as _hot keys_ , that can be configured to perform specific actions. 

Pocket PCs and Smart Phones have a number of hot keys, including:

  * User-programmable buttonsthese can be set by the user by choosing Settings ► Personal ► Buttons. For each button, the user can choose an action from the drop-down list. 

  * Action key and the direction pad keys or joystick. 

  * Soft keys that activate menus.

  * Other keys, such as Start, OK, Talk, End, and Option

Table 1. User-Programmable Hot Keys Pocket PC Buttons |  Smartphone Buttons  
---|---  
![Graphical content.](../images/cePocketPCButtons.gif) |  ![Graphical content.](../images/ceSmartphoneButtons.gif)  
  
To assign application actions to hot keys, you need to register the key to Uniface using registry settings in the [[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key.") section, and define an action for it to perform.

If you want to use hot keys in Uniface applications you need to be aware of the following:

  * Mobile devices have various button naming and numbering conventions for hot keys, whereas Uniface uses the names provided by the Windows Mobile operating system. This means that the numbers assigned to the buttons in the Buttons settings may not be the same numbers under which they are known by Uniface. 

  * Hot keys have system-wide scope, so once an application has registered a button or key, other applications cannot do so. To address this issue, some keys are assigned to Uniface menu bars. By default, the Talk, End, Volume Up, and Volume Down keys are associated with the menu bar and thus do not have system-wide scope when used as hot keys.

You can also forcibly register a key to Uniface that has already been registered to another application, but this is not recommended because it will cause the other application to function improperly.

  * The virtual keyboard (SIP) lacks a number of keys such as Esc, function keys, and a numeric key pad, so the Gold key is mapped to Shift, Enter. If there is an external keyboard attached that has a numeric keypad, the Gold key can be numeric +. Some hardware keyboards cannot distinguish between Enter and Shift Enter. For such devices, a button can be designated as the Gold key by assigning a hot key.

**Subtopics**

  * [Hot Key Names](HotKeyNames.md)  
Each Windows CE device has its own programmable buttons and keys, and its own naming conventions for these keys. Applications on mobile devices can register hot keys for their use, but to do so they must know the device-specific name. 
  * [Hot Keys Registered by Other Applications](HotKeysRegisteredByOtherApps.md)  
Hot key assignments are system-wide in scope. Once an application has registered a button or key, other applications cannot do so. The Talk, End, and volume buttons are exceptions, since they are assigned to the menu bar and do not have system-wide scope when used as hot keys.

**Related Information**  

Programming Hot Keys for Windows CE

[Defining Menus for Windows CE Applications](definingMenusForMobile.md "You can implement menus for mobile application just as you do for normal client/server applications.")