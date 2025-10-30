[📋 Table of Contents](../toc.md)

---

# Hot Key Names

Each Windows CE device has its own programmable buttons and keys, and its own naming conventions for these keys. Applications on mobile devices can register hot keys for their use, but to do so they must know the device-specific name. 

Uniface uses the button numbering as provided by the Windows Mobile operating system, but mobile devices themselves have different button numbering or naming conventions. Also, a single button can have multiple entries in the Buttons dialog, where one entry defines the action to be performed when it is pressed and released, and the other entry defines the action when it is pressed and held down for a short time.

For example:

  * On an HTC Tytn Smart Phone, Button 5 is mentioned twice in the Buttons, once as Button 5, and once as Button 5, press and hold. These entries are known to Uniface as two separate buttons, button6 and button7. 

  * The Palm Treo 750v has no numbers assigned to the buttons in the Buttons dialog, but uses the names Start, OK, Option + Send, Option + Start, Option + OK and Hold Side. In Uniface, these buttons are known as button1, button2, button3, button4, button5 and button7.

  * On the HTC Tytn Smart Phone, the Start and OK buttons are known to Uniface under the names start and ok, and they are _not_ found in the Buttons dialog. However, on the Palm Treo 750v, these buttons are known to Uniface as button1, button2, and they can be programmed in the Buttons dialog. 

  * The iPaq hx4700 with Windows Mobile 5.0 installed has five physical buttons, but there are nine entries in the Buttons dialog, Button1 to Button9. In this case the numbering corresponds with Unifaces numbering, but buttons 6, 7, 8 and 9 are not separate buttonsthey represent the press-and-hold action performed on buttons 1, 2, 3 and 4. 

You can use the Uniface hot key mappings when developing and debugging an application, or when using a device emulator. However, for each platform on which your application is deployed, you will have to ascertain the correct button mapping. 

Table 1. Uniface Registry Mappings for Hot Keys. 

On some devices there may be other buttons not mentioned in this table that correspond to other function keys than those listed here.

Key or Button Name |  Hot Key Registry Name  
---|---  
All buttons |  all  
Button 1 .. Button 15  |  button1 .. button15  
Action  |  action  
Direction pad / joystick left  |  dpadleft  
Direction pad / joystick right  |  dpadright  
Direction pad / joystick up  |  dpadup  
Direction pad / joystick down  |  dpaddown  
Rocker or wheel - up  |  rockerup  
Rocker or wheel - down  |  rockerdown  
Rocker or wheel - left1 |  rockerleft  
Rocker or wheel - right1 |  rockerright  
Start button, button with Windows logo |  start  
Ok button  |  ok  
Left softkey or menu button  |  F1  
Right softkey or menu button  |  F2  
Green phone, Talk button  |  F3  
Red phone, End button  |  F4  
Volume Up  |  F6  
Volume Down  |  F7  
or symbol button  |  F11  
  
  1. Most devices with a rocker only support rockerup and rockerdown. However, some devices have a joystick that acts as a rocker to Uniface, instead of as a direction pad. On these devices rockerup, rockerdown, rockerleft, and rockerright must be used instead of dpadup, dpaddown, dpadleft, or dpadright.

Uniface provides an all button setting that can be used for this purpose. See [[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key.").