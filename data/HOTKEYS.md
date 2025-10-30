[📋 Table of Contents](../toc.md)

---

# [hotkeys]

The [hotkeys] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup  control panel program. This program creates entries under the [hotkeys] registry key. 

Each entry in the section has the following syntax:

HotKey =  {force,}Action {:String | KeySequence}

## Arguments

  * HotKeyname of the button or key to program, such as button1, all, dpadleft, ok

  * forceforcibly registers a key to Uniface, that has been registered by another application. Use only with great care!

  * Actionaction to perform; one of: 

    * async:fires the Asynchronous Interrupt trigger and returns String in $result. $msgid will be empty, indicating that the source of the message is not a postmessage statement. 

    * macro:invokes the specified structure editor function; for example, ^RETRIEVE

    * offdoes nothing, not even its default behavior

    * defaultperforms the default action specified by the operating system; equivalent to not specifying the key at all.

  * StringASCII string to be returned in $result when the Asynchronous Interrupt trigger is fired. If not specified, the name of the key or button is returned.

  * KeySequencesequence of keystrokes to be emulated. It is meant specifically for Gold key sequences, such as ^RETRIEVE. In addition, ^GOLD is interpreted as the Gold key. If not specified, Uniface attempts to enter the name of button or key that was pressed into the field that has focus. 

![Note icon](../images/note_icon.gif)Note: When specifying async: or macro:, there must be no spaces before or after the colon.

## Description

Use the Uniface Setup control panel program to program the buttons on the device, rather than editing the registry with a registry editor. 

When the user presses one of the defined keys while the Uniface application is running, the associated action is performed. This is especially useful for mobile devices, which often feature programmable buttons which can now be mapped to Uniface structure editor functions. 

## Key and Button Names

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

## Using the all Button

To have all buttons that are programmable without the force option do the same thing, you can specify the special key name all. For example, the following setting has all buttons fire the Asynchronous Interop trigger with $result set to AnyButton: 

     [hotkeys] 
    all=async:AnyButton

If every button except one (for example the Action key) must do the same thing, you can use all to specify the action for all the keys, and then override the action for the Action button with a separate definition. For example:

     [hotkeys] 
    all=async:AnyButton
    action=async:DoAction1

You can use the following all button definition to determine the Uniface names of the buttons and keys on a device that we are not yet familiar with. For example, with the following setting and the focus on an editable field, pressing any key or button displays the button name in the field. 

     [hotkeys]
    all=macro:

## Simulating Mobile Hot Keys

To debug the code of a mobile application, you need to simulate a button press on a development PC. Because most mobile device buttons are not available on a normal keyboard, you can assign function keys on a normal keyboard to perform the same actions as the mobile buttons. For example:

     [hotkeys]
    	F1 = async:DoAction1
    	F3 = macro:^RETRIEVE

With the exception of F12, which Windows itself uses for debugging, you can assign F1 to F24

![Caution icon](../images/caution_icon.jpg)Caution:

Any function key registered in this way loses its normal function in other applications as well. For example, if you have defined F5 as a hotkey for Uniface, then it will no longer function as a refresh key in Internet Explorer. Instead, pressing F5 while Internet Explorer is on the foreground will put Uniface on the foreground. 

## Forcing Registration

Most keys can be programmed by registering them as a hot key. However, there may still be a key or button for which these techniques fail. In this case, it is possible to force the application that registered it before Uniface, to give it up. To do so, you can use the keyword force in the registry setting. For example, button7=force, async: forces button 7 to be assigned to Uniface, and the application that had it registered as a hot key before can no longer receive this button's input. 

For example, if you want to force the Talk button (F3), the phone application is no longer activated when you press this button. To reassign this button back to the phone application, you must end Uniface and restart the phone application. For some of the keys (such as the soft keys F1 and F2) a soft reset may be necessary to get them working again. 

![Caution icon](../images/caution_icon.jpg)Caution:

Be very cautious with the force option. It may cause other applications or Windows itself to misbehave, requiring a restart or soft reset. 

When used, the force keyword must be the first keyword in the value and must be followed by a comma to separate it from the Action definition. 

## Example: Assigning Hot Keys to GOLD Key Combinations

In the following example, the Gold key is assigned to button 1, and ^RETRIEVE to button 2. 

     [hotkeys]
    button1=macro:^GOLD
    button2=macro:^RETRIEVE

The following setting cause the next occurrence to be retrieved or get focus:

     [hotkeys]
    button2=macro:^NEXT_OCC

## Example: Programming Hot Key Asynchronous Actions

In the following example, a mobile device is configured to invoke the Asynchronous Interupt trigger:

    [HOTKEYS]
    button1 = async:DoAction1
    button3 = async:DoAction2

When the user presses buttons 1 or 3, Uniface catches the event, executes the Asynchronous Interupt trigger, and sets [$result](result.md "Return the result of certain Proc statements and tree widget events.") to DoAction1 if button 1 was pressed, or to DoAction2 if button 3 was pressed.

The code in the Asynchronous Interupt trigger uses the value of $result to perform the appropriate action. 

    ;Asynch Interupt trigger
    ;code to handle hot key inputs
    if ($msgid = "")
       selectcase $result
          case "DoAction1"
             ;call a local Proc module
             call RetrieveData   
          case "DoAction2"
             ;activate a component
             activate "MYCOMPONENT".exec()  
          elsecase 
             message/info "Input not recognized. No action taken."
       endselectcase
    elseif
    ;code to handle message processing
    ...
    endif

**Related Information**  

[Hot Keys on Windows CE Devices](MobileProgrammableKeys.md "Mobile devices have programmable buttons and keys, known to developers as hot keys, that can be configured to perform specific actions.")

[Asynchronous Interrupt (Component)](AsynchronousInterrupt2.md "Location for handling, at the component level, asynchronous interrupts that come from outside the application.")

[Asynchronous Interrupt (Application)](AsynchronousInterrupt.md "Location for handling asynchronous interrupts that come from outside the application, such as messages from other components.")

[Function Keys, Shortcuts, and Wildcards](defaultKeysEtc.md "You can access menus, retrieve data, and enter and manipulate data using keyboard shortcuts and mouse actions.")