[📋 Table of Contents](../toc.md)

---

# Programming Hot Keys for Windows CE

To assign application actions to hot keys, you need to register the key to Uniface, and define an action for it to perform. 

Mobile devices use various naming conventions for their hot keys. Settings in the Registry under HKEY_CURRENT_USER\Software\Uniface\Uniface Version\HOTKEYS can assign actions to these keys. 

If you are designing an application for a predetermined device, you can set mobile registry settings in the installer. Otherwise, the user can assign hot keys to actions using the Uniface Setup utility on the mobile device.

![Tip icon](../images/tip_icon.jpg)Tip: During development, these settings can be defined in the .ini file. This enables you to program function keys to perform actions so that you can debug the application.

To program and configure hot keys:

  1. Program the Asynchronous Interrupt trigger of the startup shell to recognize the button inputs.

Proc in the Asynchronous Interrupt trigger can use the value of $result to determine which key was pressed and perform specific actions based on that. 

  2. During development, assign buttons to actions in the [HOTKEYS] registry section.

Usually the action is to activate the Asynchronous Interrupt trigger or assign it to a GOLD key sequence. 

For example:
         
         [HOTKEYS]
          button1 = async:DoAction1
          button3 = async:DoAction2
          button4 = macro:^RETRIEVE

  3. When deployed on a mobile device, use the Uniface Setup utility to assign hot keys. For more information, see [Assigning Actions to Hot Keys on Windows CE Devices](configuringHotKeysOnMobileDevices.md "Using the Uniface Setup utility, users can assign application actions to mobile device keys.").

## What to Do Next

For more information, see [[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key.").

**Related Information**  

[Hot Keys on Windows CE Devices](MobileProgrammableKeys.md "Mobile devices have programmable buttons and keys, known to developers as hot keys, that can be configured to perform specific actions.")

[Hot Key Names](HotKeyNames.md "Each Windows CE device has its own programmable buttons and keys, and its own naming conventions for these keys. Applications on mobile devices can register hot keys for their use, but to do so they must know the device-specific name.")

[Hot Keys Registered by Other Applications](HotKeysRegisteredByOtherApps.md "Hot key assignments are system-wide in scope. Once an application has registered a button or key, other applications cannot do so. The Talk, End, and volume buttons are exceptions, since they are assigned to the menu bar and do not have system-wide scope when used as hot keys.")