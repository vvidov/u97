[📋 Table of Contents](../toc.md)

---

# Device Translation Table Mnemonics

Uniface uses a set of mnemonics to identify particular functions. When you define a device translation table, you define the device control codes that implement a particular function. 

Uniface ignores the case of the mnemonics, that is, uppercase and lowercase are equivalent. An single caret (^) can be used in front of a mnemonic to improve the readability of a device translation table. 

Not all commands are supported by all devices. In fact, some commands are only valid for printers but not terminals and the other way around. 

Table 1. Device Control Functions Mnemonic  |  Section  |  Explanation  | Details  
---|---|---|---  
begin_device |  Device  |  Mark start of general device information.  | Device Section  
begin_font |  Font  |  Mark start of font definition.  | Font Set Section  
begin_set |  Character Set  |  Mark start of character set definition.  | Character Set Section  
begin_table |  Delimiter  |  Mark start of the device table.  | Device Translation Table Syntax  
bli_hig |  Device  |  Set video to blink and high intensity.  |  [Video Mode Mnemonics](Defining_the_display.md "Video mode mnemonics define how the device displays characters in the various video modes and combinations.")  
bli_hig_inv |  Device  |  Set video to blink, high intensity, and inverse.   
bli_hig_inv_und |  Device  |  Set video to blink, high intensity, inverse, and underscore.   
bli_hig_und |  Device  |  Set video to blink, high intensity, and underscore.   
bli_inv |  Device  |  Set video to blink and inverse.   
bli_inv_und |  Device  |  Set video to blink, inverse, and underscore.   
bli_und |  Device  |  Set video to blink and underscore.   
blink |  Device  |  Set video to blink.   
_blink |  Device  |  Set video to blink in graphics mode.  |  [Secondary Process Color and Video Mnemonics](Defining_secondary_print_or_display_processes.md "The secondary process mnemonics instruct Uniface to perform the video feature in a secondary print or display process, that is, by printing the line a second time.")  
bol_ita |  Device,  Character Set  |  Set shape to bold and italics.  | [Character Shape Mnemonics](Defining_shapes.md "Mnemonics for defining bold, italic, and underline shapes set the device into a mode where subsequent display or print operations render the character according to the shape.")  
bol_ita_und |  Device Character Set  |  Set shape to bold, italics, and underline.   
bol_und |  Device Character Set  |  Set shape to bold and underline.   
bold (or bol) |  Device Character Set  |  Set shape to bold.   
bot_con | Character Set  |  Border bottom connector.  | [Border Character Mnemonics](Border_characters.md "The border character mnemonics define special characters used by Uniface to paint borderlines for entities, area frames, and so on in character mode. If these mnemonics are not defined, Uniface uses default characters, generally hyphens \(-\), vertical bars \(|\), and plus signs \(+\).")  
bot_left | Character Set  |  Border bottom left corner.   
bot_line | Character Set  |  Border bottom line.   
bot_right | Character Set  |  Border bottom right corner.   
buzz |  Device  |  Give a beep.  | [Sound Mnemonic](Beeping.md "Used to emit a sound, typically a beep.")  
clear_screen |  Device  |  Clear the entire screen.  | [Screen Clearing Mnemonics](Clearing_the_screen.md "The mnemonics for clearing all or parts of the screen only need to be defined for a display device, since printers do not have a screen to clear.")  
close |  Device  |  Return the device to non-Uniface state.  | Session Mnemonics  
_close |  Device  |  Reset device from graphics mode.  | Graphics Mode Mnemonics  
color |  Device  |  General color calculate command.  | [Uniface Index Color Mnemonics](Defining_color_combinations.md "Color mnemonics in the table define the 64 Uniface index color combinations.")  
color_n |  Device  |  Set to color combination n (0 through 63).   
_color |  Device  |  Colors for secondary process.  |  [Secondary Process Color and Video Mnemonics](Defining_secondary_print_or_display_processes.md "The secondary process mnemonics instruct Uniface to perform the video feature in a secondary print or display process, that is, by printing the line a second time.")  
cursor |  Device  |  Position the cursor.  | Cursor Positioning Mnemonics  
_cursor |  Device  |  Position the cursor in graphics mode.   
end_device |  Device  |  Mark end of general device information.  | Device Section  
end_font |  Font  |  Mark end of font definition.  | Font Set Section  
end_set |  Set  |  Mark end of character set definition.  | Character Set Section  
end_table |  Delimiter  |  Mark end of the device table.  | Device Translation Table Syntax  
erase_line |  Device  |  Erase a part of line.  | [Screen Clearing Mnemonics](Clearing_the_screen.md "The mnemonics for clearing all or parts of the screen only need to be defined for a display device, since printers do not have a screen to clear.")  
euc | Character Set  |  Define the EUC (Japanese) character set.  | [Double-Byte Character Set Mnemonics](Double_byte_character_sets.md "These mnemonics are recognized by the device translation table compiler as double-byte character sets")  
formfeed |  Device  |  Scroll to the top of the screen.  | Print Control Mnemonics  
gb2312 | Character Set  |  Define the GB2312 (simplified Chinese) character set.  | [Double-Byte Character Set Mnemonics](Double_byte_character_sets.md "These mnemonics are recognized by the device translation table compiler as double-byte character sets")  
hig_inv |  Device  |  Set video to high intensity and inverse.  |  [Video Mode Mnemonics](Defining_the_display.md "Video mode mnemonics define how the device displays characters in the various video modes and combinations.")  
hig_inv_und |  Device  |  Set video to high intensity, inverse, and underscore.   
hig_und |  Device  |  Set video to high intensity and underscore.   
high |  Device  |  Set video to high intensity.   
_high |  Device  |  Set video to high intensity in graphics mode.  |  [Secondary Process Color and Video Mnemonics](Defining_secondary_print_or_display_processes.md "The secondary process mnemonics instruct Uniface to perform the video feature in a secondary print or display process, that is, by printing the line a second time.")  
init |  Device  |  Initialize, for example, select keypad, then clear screen.  | Session Mnemonics  
_init |  Device  |  Initialize device in graphics mode.  | Graphics Mode Mnemonics  
inv_und |  Device  |  Set video to inverse and underscore.  |  [Video Mode Mnemonics](Defining_the_display.md "Video mode mnemonics define how the device displays characters in the various video modes and combinations.")  
inverse |  Device  |  Set video to inverse.   
_inverse |  Device  |  Set video to inverse in graphics mode.  |  [Secondary Process Color and Video Mnemonics](Defining_secondary_print_or_display_processes.md "The secondary process mnemonics instruct Uniface to perform the video feature in a secondary print or display process, that is, by printing the line a second time.")  
ita_und |  Device Character Set  |  Set shape to italics and underline.  | [Character Shape Mnemonics](Defining_shapes.md "Mnemonics for defining bold, italic, and underline shapes set the device into a mode where subsequent display or print operations render the character according to the shape.")  
italic (or ita) |  Device Character Set  |  Set shape to italics.   
ksc5601 | Character Set  |  Define the KSC5601 (Korean) character set.  | [Double-Byte Character Set Mnemonics](Double_byte_character_sets.md "These mnemonics are recognized by the device translation table compiler as double-byte character sets")  
linefeed |  Device  |  Line feed.  | Print Control Mnemonics  
meta_Variant |  Device  | External character set of the translation table | [Meta_Variant](meta_Variant.md "Identifies the meta variant character set for which the current translation table is intended. It ensures that Uniface meta character definitions used in translation table definitions prior to Uniface 9 are automatically mapped to Unicode characters.")  
mid_con | Character Set  |  Border middle connector.  | [Border Character Mnemonics](Border_characters.md "The border character mnemonics define special characters used by Uniface to paint borderlines for entities, area frames, and so on in character mode. If these mnemonics are not defined, Uniface uses default characters, generally hyphens \(-\), vertical bars \(|\), and plus signs \(+\).")  
mid_left | Character Set  |  Border middle left corner.   
mid_line | Character Set  |  Border middle line.   
mid_right | Character Set  |  Border middle right corner.   
mode_n |  Device  |  Specify the dimensions for mode n (0 through 7).  | [Dimension Mnemonics](Defining_dimensions.md "The dimension control mnemonics define the various dimension modes the device supports, for example, portrait, landscape, condensed print, A3, and A4 format. The current mode_ is activated, after init, at the start of a session and when the display is refreshed.")  
normal (or nor) |  Device  |  Reset to normal shape.  |  [Video Mode Mnemonics](Defining_the_display.md "Video mode mnemonics define how the device displays characters in the various video modes and combinations.")  
novideo |  |  Reset to normal video.   
null |  Device  Character Set  Font | Delimitor | [Null Mnemonics](Disabling_a_specific_function_explicitly.md "The ^NUL mnemonic \(and its equivalents ^0 and ^\\0\) is interpreted as a delimiter.")  
printer_inverse | Character Set  |  Character used with _inverse, default is ..  | Secondary Process Character Mnemonics  
printer_underscore | Character Set  |  Character used with _underscore, default is _.   
reset | Character Set  |  Shift out of the current character set.  | [Character Set Selection Mnemonics](Character_set_selection.md "The character set selection mnemonics instruct Uniface how to select and manipulate meta character sets.")  
return |  Device  |  Carriage return (without line feed).  | Print Control Mnemonics  
scroll_down |  Device  |  Scrolling functions; shift a section of the screen.  | Scrolling Mnemonics  
scroll_left |  Device   
scroll_right |  Device   
scroll_up |  Device   
select | Character Set  |  Shift into the character set being defined.  | [Character Set Selection Mnemonics](Character_set_selection.md "The character set selection mnemonics instruct Uniface how to select and manipulate meta character sets.")  
sjis | Character Set  |  Define the SJIS (shift Japanese) character set.  | [Double-Byte Character Set Mnemonics](Double_byte_character_sets.md "These mnemonics are recognized by the device translation table compiler as double-byte character sets")  
tca | Character Set  |  Define the TCA (traditional Chinese) character set.   
top_con | Character Set  |  Border top connector.  | [Border Character Mnemonics](Border_characters.md "The border character mnemonics define special characters used by Uniface to paint borderlines for entities, area frames, and so on in character mode. If these mnemonics are not defined, Uniface uses default characters, generally hyphens \(-\), vertical bars \(|\), and plus signs \(+\).")  
top_left | Character Set  |  Border top left corner.   
top_line | Character Set  |  Border top line.   
top_right | Character Set  |  Border top right corner.   
underline (or und) |  Device Character Set  |  Set shape to underline.  | [Character Shape Mnemonics](Defining_shapes.md "Mnemonics for defining bold, italic, and underline shapes set the device into a mode where subsequent display or print operations render the character according to the shape.")  
underscore | Character Set  |  Set video to underscore.  |  [Video Mode Mnemonics](Defining_the_display.md "Video mode mnemonics define how the device displays characters in the various video modes and combinations.")  
_underscore |  Device  |  Set video to underscore in graphics mode.  |  [Secondary Process Color and Video Mnemonics](Defining_secondary_print_or_display_processes.md "The secondary process mnemonics instruct Uniface to perform the video feature in a secondary print or display process, that is, by printing the line a second time.")  
vert_left | Character Set  |  Border left vertical.  | [Border Character Mnemonics](Border_characters.md "The border character mnemonics define special characters used by Uniface to paint borderlines for entities, area frames, and so on in character mode. If these mnemonics are not defined, Uniface uses default characters, generally hyphens \(-\), vertical bars \(|\), and plus signs \(+\).")  
vert_mid | Character Set  |  Border middle vertical.   
vert_right | Character Set  |  Border right vertical.   
view_bot | Character Set  |  Entity bottom line in View mode.  | View Mode Character Mnemonics  
view_cc | Character Set  |  Copyright character.  | [Copyright and Menu Mnemonics](Miscellaneous_symbols.md "These mnemonics define the appearance of a few characters used in applications")  
view_check | Character Set  |  Appearance of a check box when on in character mode.  | [Character Mode Widget Mnemonics](Character_mode_widget_appearance.md "These mnemonics define the appearance of various widgets in a character mode application \($GUI=$CHR\). Each of these mnemonics has a default appearance.")  
view_check_null | Character Set  |  Appearance of a tri-state check box when null in character mode.   
view_check_off | Character Set  |  Appearance of a check box when off in character mode.   
view_cr | Character Set  |  Carriage return character in View mode.  | View Mode Character Mnemonics  
view_dropdown | Character Set  |  Drop-down list indicator in character mode.  | [Character Mode Widget Mnemonics](Character_mode_widget_appearance.md "These mnemonics define the appearance of various widgets in a character mode application \($GUI=$CHR\). Each of these mnemonics has a default appearance.")  
view_ff | Character Set  |  Form feed character in View mode.  | View Mode Character Mnemonics  
view_frame | Character Set  |  Frame character in View mode.   
view_ht | Character Set  |  Horizontal tab character in View mode.   
view_menu | Character Set  |  Menu character.  | [Copyright and Menu Mnemonics](Miscellaneous_symbols.md "These mnemonics define the appearance of a few characters used in applications")  
view_menu_check | Character Set  |  Appearance of a checked menu item in character mode.  | [Character Mode Widget Mnemonics](Character_mode_widget_appearance.md "These mnemonics define the appearance of various widgets in a character mode application \($GUI=$CHR\). Each of these mnemonics has a default appearance.")  
view_menu_cascade | Character Set  |  Indicator of a cascading menu item in character mode.   
view_mid | Character Set  |  Entity middle line in View mode.  | View Mode Character Mnemonics  
view_moredown | Character Set  |  More below indicator in character mode.  | [Character Mode Widget Mnemonics](Character_mode_widget_appearance.md "These mnemonics define the appearance of various widgets in a character mode application \($GUI=$CHR\). Each of these mnemonics has a default appearance.")  
view_moreup | Character Set  |  More above indicator in character mode.   
view_push_null | Character Set  |  Default text for a command button in character mode.   
view_radio | Character Set  |  Appearance for a radio button when on in character mode.   
view_radio_off | Character Set  |  Appearance for a radio button when off in character mode.   
view_top | Character Set  |  Entity top line in View mode.  | View Mode Character Mnemonics  
view_vert | Character Set  |  Entity left or right vertical line in View mode.   

**Related Information**  

Parameters in the Output Sequence