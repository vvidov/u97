[📋 Table of Contents](../toc.md)

---

# Defining Non-Maximized Forms for Windows CE

Normal mobile applications have windows that are maximized and not resizable, and this is the default behavior of Uniface forms on mobile devices. It is possible to define non-maximized forms, but this is not standard mobile behavior.

![Tip icon](../images/tip_icon.jpg)Tip: It is recommended that you avoid using non-maximized forms on mobile devices because the appearance and behavior is not standard for mobile devices, and can be confusing for users. 

For forms that are not maximized:

  * The menu bar appears to be detached from the form because it is located at the bottom of the screen, rather than the bottom of the form. Users may interpret this as the application menu, when it is actually the form menu.

  * If there is no title bar, the [ok] button or [x] button in the taskbar does not belong to the main form of the application, as would be expected, but to the current non-maximized form.

If you decide that your application requires a form that is not maximized, you can do the following:

  1. Ensure that the form size is no larger than the screen size of the mobile device. 

If it is larger, the display area will be resized to fit the application window (on Mobile, this is the entire area between taskbar and menu bar), and scrollbars added. (This is because the automaximize setting in the [upi] section of the .ini file is set on by default.) The result is that the form will be maximized, even if you have otherwise defined it to be non-maximized.

  2. Choose Go To ► Window Properties.

  3. Select one, or both, of the following properties:

     * Captioninclude a title bar

     * Window Type: Secondarydisplay the form in a secondary window; such a window is not maximized, and is not covered by a primary window. 

  4. Optionally, select OK Button (Mobile) to include an [ok] button.

     * If the form has a title bar (Caption is selected), the [ok] button is included on the title bar.

     * If the form does not have a title bar, the [ok] button appears in the taskbar, replacing the default [x] button that minimizes the whole application. 

![Note icon](../images/note_icon.gif)Note: The function of the [x] button in the taskbar is not under Uniface controlit is a system-wide setting that the user can configure to either minimize or close the application. The default function is to minimize the application. The application can only be closed by GOLD keys, or the exit or return Proc statements. 

  5. Optionally, if you selected the Caption property, you can choose Close to include a [x] button in the title bar. This will close the form, rather than the application.

![Note icon](../images/note_icon.gif)Note: Although you can select Iconize and Maximize to include minimize and maximize buttons, they are invisible until tapped, so it is recommended that you not select these options. The System Menu property has no function on mobile devices.

**Related Information**  

Caption

Secondary Window