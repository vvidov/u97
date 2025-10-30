[📋 Table of Contents](../toc.md)

---

# Hot Keys Registered by Other Applications

Hot key assignments are system-wide in scope. Once an application has registered a button or key, other applications cannot do so. The Talk, End, and volume buttons are exceptions, since they are assigned to the menu bar and do not have system-wide scope when used as hot keys.

Because most hot key assignments have system-wide scope, if another application has registered a button or key before Uniface has had a chance to do so, Unifaces attempt to register the button or key as hotkey will fail. When the hot key is pressed, the other application is brought to the foreground and will handle the key or button press instead of Uniface. 

It is not possible for Uniface to register the following buttons and keys because they are claimed by Windows itself of the telephone application: 

  * Left and right soft keys used to function with the menu bars of applications (F1 and F2). 

  * OK button (ok)

  * Talk and End buttons (F3 and F4)

  * Volume buttons (volumeup and volumedown)

To enable Uniface to make use of these buttons, they are associates with a menu bar. In this way, as long as your Uniface form has a menu bar, these buttons can still be programmed. If it does not have a menu bar, you need to force their registration for them to work with Uniface.

These buttons are not registered as hot keys unless forced, so if Uniface is not the foreground application, they are not sent to Uniface. 

## Forcing Registration

Most keys can be programmed either by registering them as a hot key or assigning them to a menu bar. However, there may still be a key or button for which these techniques fail. If it is essential to be able to program such a key or button, it is possible to force the application that registered it before Uniface to give it up. 

![Caution icon](../images/caution_icon.jpg)Caution:

Be very cautious with the force option. It may cause other applications or Windows itself to misbehave, requiring a restart or soft reset. 

**Related Information**  

[Defining Menus for Windows CE Applications](definingMenusForMobile.md "You can implement menus for mobile application just as you do for normal client/server applications.")