[📋 Table of Contents](../toc.md)

---

# Configuring and Using the Proc Editor

Configuring the Proc Editor

  * To customize syntax highlighting colors and tab size:

    1. Click the Uniface icon in the title bar, choose Setup, then click the Editor tab.

    2. Choose the colors and tab size you prefer.

These colors are stored and can also be set in the [PROCBOX] section of the usys.ini file.

  * To set Proc Editor preferences, choose Utilities ► Preferences ► Proc Editors.

  * To set the maximum number of tags that are dynamically updated as you type in the Proc Editor, set the maxtags property for Proc Editor in usys.ini. 

For example:
        
        ;usys.ini in uniface\adm
        [widgets]
        ...
        ; Custom widgets for development environment
        RichEdit=urichedit(font=procboxfont;procbox=on;maxtags=100)

If the number is too large, you may experience performance problems as you type. The default is 20. For more information, see [maxtags](maxtags.md "Set the maximum number of tags that can be dynamically updated while typing in the Proc Editor.").

Using the Proc Editor

  * To complete a keyword:

    1. Start typing a Proc keyword (such as a statement, function, precompiler directive, or compiler-time constant) 

    2. Press Tab until the keyword you want to use is inserted.

For example, when you type sel followed by Tab, the keyword selectdb is displayed. Press Tab again and selectcase is displayed. After the complete keyword list is displayed, the list is exited and a standard tab action is performed. 

    3. To move backward in the list, press Shift+Tab. 

  * To get help about a Proc keyword, position the cursor on a Proc keyword and press F1. 

The appropriate reference description is displayed in the Uniface Library.