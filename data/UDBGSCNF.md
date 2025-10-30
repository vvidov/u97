[📋 Table of Contents](../toc.md)

---

# Debugger Preferences

Specify general preferences for the Debugger and save and load state settings in the configuration file. 

Preferences control or specify:

  * Whether the Debuggers active state should be loaded and applied at Debugger startup (from the last-used state or the default state) 

  * Whether the active state should be saved (as the last-used state) at Debugger shutdown 

  * The Debugger form windows to be opened at startup 

  * The Open Structure form should do an automatic retrieve on startup 

  * Individually tailored, named states that can be saved for use in later Debugger sessions 

When you start the Debugger for the first time, the Debugger attempts to load a configuration file (udbg.cnf). If it finds no preferences, it establishes a default state to be used for the active Debugger session. This default state is saved only if On close: save stateis selected, or if you click Save.

Two unnamed states are always written to the configuration file on savethe last-used state and the default state.

## Debugger Preferences

On startup: apply default state

Apply the default state from the configuration file to the current active state on Debugger startup.

On startup: apply last state

Apply the default state from the configuration file to the current active state on Debugger startup. 

On close: save state

Save the Debuggers preferences and internal list of states to the configuration file when the Debugger is closed.

On startup: open Browser

Open the Browser window when the Debugger is started.

On startup: open Quick Watch

Open the Quick Watch window when the Debugger is started.

On startup: open Settings

Open the Settings window when the Debugger is started. 

On startup: open Error Context

Open the Error Context window when the Debugger is started. 

On startup: open Message Frame

Open the Message Frame window when the Debugger is started. 

On startup: open Call Stack

Open the Call Stack window when the Debugger is started. 

On startup: open Preferences

Open the Debugger Preferences window when the Debugger is started. 

Automatic retrieve for Open Structure

Automatically retrieve data when starting the Open Structure window. Selected by default. 

State of Breakpoint, Settings, and Watches stored as:

Apply the default state, last-used state, or specify and apply named states that you can individually tailor for your specific debugging needs. 

  * Addadd a new named state to the Debuggers internal list of states, using the name and description you enter. Click the `Save` to insert a new section with this name and description, containing the current active state, in the configuration file. 

  * Removeremove the currently selected named state from the Debuggers internal list of states. 

  * Updateupdates the selected named state in the Debuggers internal list of states, using the current active state. 

  * Update Defaultupdates the default state using the current active state. This is handy for establishing a minimum set of preferences settings, breakpoints, and watches, that you can use for any debugging session. 

  * Applychanges the current active state using the selected named state. 

  * Apply Defaultchanges the current active state using the default state in the Debugger s internal list of states.

##  Buttons

  * Closeclose the Preferences form, keeping your changes to preferences and Debugger state, but not storing them permanently. 

  * Savesave the current preferences and Debugger state to the configuration file, including any changes you made to the preferences, the active state, the default state, and named states. 

  * Loadload the configuration file. 

**Subtopics**

  * [On startup: apply default state](PREF_APPDEF.md)  
Apply the default state from the configuration file to the current active state on Debugger startup. 
  * [On startup: apply last state](PREF_APPLAST.md)  
Apply the last-used state from the configuration file to the current active state on Debugger startup. 
  * [On startup: open Browser](PREF_BROWSER.md)  
Open the Browser window when the Debugger is started. 
  * [On startup: open Call Stack](PREF_CALL.md)  
Open the Call Stack window when the Debugger is started. 
  * [On startup: open Error Context](PREF_ERROR.md)  
Open the Error Context window when the Debugger is started. 
  * [On startup: open Message Frame](PREF_MESS.md)  
Open the Message Frame window when the Debugger is started. 
  * [On startup: open Preferences](PREF_PREFWIN.md)  
Open the Debugger Preferences window when the Debugger is started. 
  * [On startup: open Quick Watch](PREF_QWATCH.md)  
Open the Quick Watch window when the Debugger is started. 
  * [On startup: open Settings](PREF_SETTINGS.md)  
Open the Settings window when the Debugger is started. 
  * [On close: save state](PREF_SAVSET.md)  
Save the Debuggers preferences and internal list of states to the configuration file when the Debugger is closed. 
  * [Automatic retrieve for Open Structure](PREF_AUTORET.md)  
Automatically retrieve data when starting the Open Structure window. Selected by default. 
  * [Name and Description](PREF_NAMEDESC.md)  
Enter a name and description for the new named state. 

**Related Information**  

Settings