[📋 Table of Contents](../toc.md)

---

# User Interface Features Supported in Windows CE

Most standard features for creating a client/server user interface are supported for Windows CE.

Table 1. Supported User Interface Elements User Interface Element |  Remarks  
---|---  
Form components |  A form can have a background image, but it should be modal (unless it contains a tab widget), should not have a title bar, and should not be resizable.  The width of a form can be no more than 100 characters. This is more than three times too large for a properly-designed mobile application, so it is not recommended. A maximum of 50 forms can be open simultaneously.   
Menus |  Normal menu bars, pop-up menus, and submenus are supported. The soft key menu available on Windows Mobile 5.0 is also supported. For more information, see [Menus on Windows CE Devices](MobileMenus.md "Windows CE supports menu bars and pop-up menus. The use of a menu that can be activated by soft keys is encouraged.").  
Panels (Toolbars) |  Panels can be used for both application shell and forms.  
Area frames, line frames, and split bars  |  Given the small screen area of mobile devices, these graphic elements should only be used if there is enough room.  
Labels |  Supported  
Widgets |  Most widgets are supported, but restrictions apply on some widgets.   
Programmable Keys |  For more information, see [Hot Keys on Windows CE Devices](MobileProgrammableKeys.md "Mobile devices have programmable buttons and keys, known to developers as hot keys, that can be configured to perform specific actions.") and [[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key.")..  
Message Line |  To save space, it is better not to have a message (status) line on mobile applications. To hide the message line, set the MsgLines initialization setting to 0. It will not actually disappear, but it will be obscured by the forms of the application.  The registry key on the Windows CE device is HKEY_CURRENT_USER\Software\Uniface\Uniface Version\upi\msglines  
OK Buttom |  By default, the task bar in a mobile application contains an X button that minimizes the application. You can replace this with an OK button that saves changes and exits the application using the u OK Button window property. For more information, see OK Button (Mobile).  
  
## Widgets

The following widgets are not supported for Windows Mobile: 

  * Grid 

  * Drag and drop 

  * Meter 

  * OCX container 

  * OLE container 

  * Rich Edit Box

Table 2. Supported Widgets Widget |  Limitations  
---|---  
Checkbox  |  None  
Color Box  |  None  
Color List  |  None  
Combo Box  |  None  
Command button  |  No Tool Tip functionality   
Drop-Down List  |  None  
Edit box  |  None  
Hyperlink  |  None  
Label  |  None  
List box  |  None  
Map  |  The properties Rollover Image Type, Rollover Image Name, Sense and Tool Tip are not supported. The Highlight property only supports the solid value.  
Month Calendar  |  None  
Output Box  |  The Output Channel property does not support the Compiler value.   
Picture widget  |  It can display glyphs (with ^ prefix) and files (with @ prefix) of type BMP, JPG, TIFF, GIF, PCX, PBM, TGA and small icon's. Other file types supported on Windows are not supported.  The Tool TIp Text and Switch Palette properties are not supported. The Frame property does not support the Round value.   
Progress Bar  |  None  
Radio Group  |  None  
Slider  |  None  
Spin Button  |  None  
Tab  |  None  
Tree  |  Drag and drop behavior is not supported.  
Unifield  |  None  
  
**Subtopics**

  * [Menus on Windows CE Devices](MobileMenus.md)  
Windows CE supports menu bars and pop-up menus. The use of a menu that can be activated by soft keys is encouraged.
  * [Hot Keys on Windows CE Devices](MobileProgrammableKeys.md)  
Mobile devices have programmable buttons and keys, known to developers as _hot keys_ , that can be configured to perform specific actions.