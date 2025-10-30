[📋 Table of Contents](../toc.md)

---

# Configuring the Uniface Debugger

You can configure the Uniface Debugger by setting breakpoints and watches, and selecting preferences and settings from the View menu. The Uniface Debugger settings, watches, and breakpoints make up its state, which can be saved to the configuration file for repeated use.

  1. Choose View ► Settings, click the desired tab, and select the various diagnostic settings you want. Then click Apply. 

Tab | Purpose  
---|---  
I/O Print |  Choose the level of I/O messages that are displayed in the message frame or transcript window.   
Tracing |  Choose the level or type of Proc-related tracing to be displayed in the message frame or transcript window.   
Triggers |  Choose the triggers you want to be enabled or disabled for debugging, or those that you want to be set as breakpoints.   
Errors | Set a specific Proc error value ($procerror) as a breakpoint.   
Message Frame |  Specify whether the clrmess Proc instruction is enabled or disabled (the default in the Debugger), and display location of application messages.   
  
For information on specific settings, click F1 to display the online help.

![Note icon](../images/note_icon.gif)Note: The Triggers and Errors tabs enable you to set general breakpoints. You can also set specific breakpoints in the Debugger main window. See Working with Breakpoints. 

  2. Choose View ► Preferences, and select the desired Debugger startup, close, and display preferences. 

By default, On close: save state & preferences is selected. This ensures that the current state is automatically saved when the Debugger is closed. You can change this, and any other preferences as desired.

  3. Optionally, save the current state as a named state.

     1. Click Add and provide a name and description for the state.

     2. Click the Save to insert a new section with this name and description, containing the current active state, in the configuration file. 

     3. If you want to update the default state using the current active state, click Update Default. 

![Tip icon](../images/tip_icon.jpg)Tip: This is handy for establishing a minimum set of preferences, settings, breakpoints, and watches, that you can use for any debugging session. 

![Note icon](../images/note_icon.gif)Note: If you have set any watches or breakpoints, these are also saved under tha named state.

  4. Click Save to save the current settings and preferences.

**Related Information**  

Debugger State