[📋 Table of Contents](../toc.md)

---

# Gold and Super Key Combinations

Gold and Super key combinations are defined with ^GOLD_BASE_SET. By default, these key combinations are available in all keyboard translation tables in the USYS library that support a Gold key. 

For more information, see [Default Key Combinations](Defining_the_default_key_combinations.md "A complete set of keystroke combinations is available in all the keyboard translation tables supplied in the USYS library. These keystroke combinations are defined by the macro ^GOLD_BASE_SET and are the same for every keyboard, unless they are not defined in the keyboard translation table being used. These, or default mappings of your own, should be included in any keyboard translation table you create.").

## Gold key

When used within a field, many Gold key combinations are recognized only in unifields and not as another type of widget. This is indicated in the column Unifield only?. 

To locate keys `[Gold]`, `[Insert]`, `[Remove]`, and `[Detail]`, see the keyboard layout for your keyboard. 

Table 1. Function key combinations for all keyboards Keystrokes |  Structure editor function |  Use only in Unifields |  Meaning  
---|---|---|---  
_Subfield separator_ :  
Gold ;  |  |  |  Subfield separator.   
_Profile characters_ :   
Gold *  |  |  |  Match 0-n characters.   
Gold ?  |  |  |  Match any single character.   
Gold =  |  |  |  Is equal to.   
Gold > |  |  |  Is greater than.   
Gold < |  |  |  Is less than.   
Gold !  |  |  |  Logical NOT.   
Gold & |  |  |  Logical AND.   
Gold |  |  |  |  Logical OR.   
_Other Gold key combinations_ :  
Gold Space  |  |  |  SUPER key.   
Gold A  |  ^ACCEPT  |  |  Activate the Accept trigger for the current component.   
Gold B  |  ^BOLD  |  Y  |  Toggle the Bold character attribute.   
Gold C  |  ^MENU  |  |  Activate a <Menu> trigger.   
Gold D  |  ^DETAIL  |  |  Activate a Detail trigger.   
Gold E  |  ^ERASE  |  |  Activate the Erase trigger for the current component.   
Gold F  |  ^FRAME  |  Y  |  Run the Define Frame form.   
Gold G  |  ^CLEAR  |  |  Activate the Clear trigger for the component.   
Gold H  |  ^HELP  |  |  Activate a Help trigger.   
Gold I  |  ^ITALIC  |  Y  |  Toggle the Italic character attribute.   
Gold J  |  ^COMPOSE  |  |  Activate the compose character facility  
Gold K  |  ^KEY_HELP  |  |  Display the keyboard help message.   
Gold L  |  ^PULLDOWN  |  |  Activate the menu bar.   
Gold M  |  ^MESSAGE  |  |  Display the message frame.   
Gold N  |  ^RETRIEVE_SEQ  |  |  Activate the Retrieve Sequential trigger.   
Gold O  |  ^INS_OVER  |  Y  |  Toggle the Insert/Overstrike mode.   
Gold P  |  ^PRINT  |  |  Activate the Print trigger.   
Gold Q  |  ^QUIT  |  |  Activate the Quit trigger.   
Gold R  |  ^RETRIEVE  |  |  Activate the Retrieve trigger.   
Gold S  |  ^STORE  |  |  Activate the Store trigger.   
Gold T  |  ^RULER  |  Y  |  Start the Ruler form.   
Gold U  |  ^UNDERLINE  |  Y  |  Toggle the Underline character attribute.   
Gold V  |  ^VIEW  |  Y  |  Toggle the View mode.   
Gold W  |  ^SQL  |  |  Run the SQL form.   
Gold X  |  ^ATTRIBUTE  |  |  Toggle the session panel and toolbar.   
Gold Y  |  ^SWITCH_KEY  |  |  Activate the Switch Keyboard trigger.   
Gold Z  |  ^ZOOM  |  N |  Zoom the current field incrementally.   
Gold Gold Z  |  ^QUICK_ZOOM  |  N |  Zoom the current file to the maximum zoom size in one step.   
Gold .  |  ^SELECT  |  Y  |  Select mode on.   
Gold Gold .  |  ^RESET_SELECT  |  Y  |  Select mode on.   
Gold ,  |  ^FIND_TEXT  |  Y  |  Search for the current profile.   
Gold Gold ,  |  ^PROFILE  |  Y |  Define a profile for the next ^FIND_TEXT.   
Gold Gold  |  (none)  |  |  No action, that is, cancels the outstanding Gold request.   
INSERT DETAIL  |  ^INS_FILE  |  Y  |  Insert a file into the current field.   
REMOVE DETAIL  |  ^REM_FILE  |  Y  |  Remove the current field into a file.   
  
In character mode, ^ZOOM, and ^QUICK_ZOOM also work in list boxes, drop-down lists, and radio groups. 

^FIND_TEXT and ^PROFILE work only in Unifields and the Rich Edit Box.

## Super key

The Super key combinations allow you to enter composite structure editor functions. By default, the Super key is defined as Gold Space. If this does not work, check your keyboard translation table. 

In addition to the Super key combinations shown in the figure, the combination Super * (usually Gold Space *) maps to the structure editor function ^REFRESH. 

In general, the first character entered following the Super key sets a mode, while the second character applies that mode to a suitable object. In the figure: 

  * Single bullet () indicates a Super key combination that operates only in a unifield. 

  * Double bullet () indicates a Super key combination that operates on other parts of a component. 

  * Empty cell indicates a combination that has no effect. 

Figure 1. SUPER key combinations  
![SUPER key combinations](../images/sup_key_comb.jpg)

  * use either F or Tab for Field. 

  * use either X or ^DETAIL for Named File. 

  * where allowed, when you omit the first character of a SUPER key combination, the current direction mode (that is, Next or Previous) applies. For example, after establishing the Previous mode, you can repeatedly use Gold Space O to move to previous occurrences. You cannot, however, repeatedly omit an action character, such as Insert. For example, if you enter Gold Space O after you enter Gold Space I O, the result is to move to the Next or Previous occurrence, rather than to insert a new occurrence. 

In some cases, by omitting the second character of a SUPER key combination, you can set a mode or action without immediately applying it to an object. Where allowed, you can then apply such a mode or action to an object by omitting the first character of the next SUPER key combination in the same edit session. For example, you might enter Gold Space I followed by Gold Space L to insert a line in text. However, after applying an action to an object, you must specify the action once again. To insert a second line, therefore, you must use Gold Space I L (or Gold Space I Gold Space L). 

  * only in character mode.