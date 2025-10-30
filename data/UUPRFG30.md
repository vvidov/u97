[📋 Table of Contents](../toc.md)

---

# Component Editor Preferences

Set the preferences for the default behavior of the Component Editor, including compilation, the Layout Editor for forms and reports, and the Copy as HTML functionality for server pages. (To set the preferences for the Server Page Layout Editor, use the Tools menu in the Layout Editor itself. )

Click Default to restore the Uniface defaults for these preferences. 

## Fields

Compile | 

  * [Compress Component](COMPILE_AND_COMPRESS.md "Determine whether components are compressed during compilation.")
  * [Test After Compile](TEST_AFTER_COMPILE.md "Specify whether the component is tested after it has been compiled without errors.")
  * [Generate Proc Listing](GENERATE_PROC_LISTING.md "Specify whether to generate a Proc listing each time you compile a component, and the type of Proc listing you want.")
  * [Map #Include not found message](MapIncludeNotFoundMessage.md "Set the message severity for the #Include not found compiler message.")
  * [Generate Info Messages](GENERATE_INFO_MESSAGES.md "Specify whether compilation information is generated each time you compile a component.")
  * [Server Page Layout](serverpageLayout.md "Specify the default location for server page layouts")

---|---  
Form/Report Layout Editor | 

  * [Layout Editor](Paint_Tableau.md "Indicate whether to display the Layout Editor when the Component Editor starts.")
  * View Mode
  * [Tool Palette](SHOW_TOOL_PALETTE.md "Specify whether the Tool Palette is displayed in the Component Editor.")
  * [Status Box](SHOW_STATUS_BOX.md "Specify whether the Status Box is displayed in the Component Editor.")
  * [Entity Border](ENTITY_FRAME_BORD.md "Specify whether entity borders are displayed in View mode.")
  * [Field Border](FIELD_FRAME_BORDER.md "Specify whether field borders are displayed in View mode.")
  * [Area Frame Border](AREA_FRAME_BORDER.md "Indicate whether a border is displayed around form areas.")
  * [Page Border](PAGE_FRAME_BORDER.md "Indicate whether header, trailer and break frame borders are displayed in View mode.")
  * [Save Settings](SAVE_SETTINGS.md "Specify whether the current settings are saved as the default for subsequent Component Editor sessions.")
  * [Lock Component Position](FIX_FORM_POSITION.md "Specify whether the component position is locked.")
  * [Lock Component Size](FIX_FORM_SIZE.md "Specify whether the component size is locked.")
  * [Initial Values](InitialValuesPref.md "Specify whether the initial value for a field \(if defined\) is displayed in the Layout Editor for forms and reports.")
  * [Background Image](SHOW_BACKGROUND_IMAGE.md "Specify whether the background image is displayed in an image field on the Component Editor.")
  * [Grid Dots](SHOW_GRID.md "Specify whether the character cell grid is displayed. Use this grid to align objects when painting a component.")

Pop-up Menu | 

  * [Show Video Attributes](SHOW_VIDEO_ATTRIBUTES.md "Specify whether to enable the video attributes Underline, Inverse, Bright and Blink as part of the pop-up menu in the Component Editor.")
  * [Show Display Options](SHOW_DISPLAY_OPTIONS.md "Specify whether to enable Display Options in the pop-up menu.")

Other | 

  * Rename: [Keep properties](KEEP_PROPERTIES.md "Specify whether you want to retain the properties of an object when you rename it.")
  * XML Client Editor

Copy as HTML Options

Table 1. Options for Uniface Objects in Server Page Layouts Option |  Applies To |  Remarks  
---|---|---  
Selected Object |  DSP |  USP |    
Format |  Any |  X |  |  For more information, see Format.  
Action on Layout Element |  Any |  X |  X |  Available only when binding an element selected in the Server Page Layout Editor. For more information, see Action on Layout Element.  
Layout Style |  Entity Multiple objects  |  X |  X |  For DSPs,  Format must be set to Layout in HTML Format. For more information, see Layout Style.  
Maximum Occurrences |  Entity occurrence |  |  X |  For DSPs, occurrences are handled in Proc. For more information, see [Maximum Occurrences](Maximum_Occurrences.md "Positive integer that specifies the maximum number of occurrences to be displayed.This field does not have a default value.").  
Start At |  Entity occurrence |  |  X |  For more information, see [Start At](Start_At.md "Specify the occurrence where the current entity should begin to retrieve datathe first occurrence \(default\) or the current occurrence. The default is to start at the first occurrence.").  
At Least One Occurrence |  Entity occurrence |  |  X |  For more information, see [At Least One Occurrence](At_Least_One_Occurrence.md "At least one occurrence of the current entity appears when the server page is run. Default is true.").  
Document Style |  Component |  |  X |  For more information, see Document Style.  
  
## How to

  * [Setting Development Preferences](DEFINING_YOUR_PREFERENCES.md "You can set preferences for the Uniface Development Environment using the Utilities menu.")

  * [Setting Preferences for the Server Page Layout Editor](Preferences_Layout_Editor.md)

**Related Information**  

[Uniface Preferences](PREFERENCES.md "Uniface lets you customize some aspects of the Uniface Development Environment, depending on your permissions.")