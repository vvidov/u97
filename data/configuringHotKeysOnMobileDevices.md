[📋 Table of Contents](../toc.md)

---

# Assigning Actions to Hot Keys on Windows CE Devices

Using the Uniface Setup utility, users can assign application actions to mobile device keys. 

## Before You Begin

This is only feasible if the application has been programmed to handle input from mobile device keys.

To assign actions to hot keys:

  1. After installing Uniface and the application on the mobile device, choose Settings, click the System tab, and start Uniface Setup.

A list of applications is shown, which at first will consist of only (default).

  2. Tap (default) to select the configuration of the default button behavior for all Uniface applications. 

Alternatively, to set up the behavior of buttons for a specific Uniface application:

     1. Choose menu option Menu ► New. 

This displays an empty line with the cursor in it. 

     2. Type the name of the startup shell of the application.

     3. Choose to add an entry for your application.

  3. Tap on the Select menu item, or double tap the line of your choice, to display the Device Buttons tab dialog.

  4. Add button definitions. 

     1. Press a key to add the device-specific name for that key, or choose New to add an entry.

If you pressed a key, the name of the key should be added. If this does not happen and the device does something else, such as changing the volume or opening an application, the key is, by default, not available for programming. 

You can override this behavior, although it is not recommended. To do so, choose menu item Menu ► New to create a new button line. Replace the generated name with the name of your key, and . In the dropdown list, prefix force to your selection. 

If you pressed New, a sequentially numbered button definition is added, such as button1.

     2. Edit the name of the new definition to the desired key, for example rockerup.

For each definition, select the Action. In the case of macro and async, enter the macro or operation.

  5. Click OK to accept the changes. Choose Cancel to exit the application.

**Related Information**  

[[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key.")

Programming Hot Keys for Windows CE