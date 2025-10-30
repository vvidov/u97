[📋 Table of Contents](../toc.md)

---

# Copy as HTML / Insert Uniface Objects / Bind to Uniface Objects

Select the object or objects to insert in the Web layout.

The title and options available in this dialog depend on how it was started. It can be started from the Component Editor or Server Page Layout Editor when creating static and dynamic server pages, and it is started from the Migration Utility when converting server pages from previous versions of Uniface.

## Fields

Select Uniface Objectslists all objects in the component structure. If the component is a static server page, it also shows an object representing the occurrence.

Table 1. Options for Uniface Objects in Server Page Layouts Option |  Applies To |  Remarks  
---|---|---  
Selected Object |  DSP |  USP |    
Format |  Any |  X |  |  For more information, see [Format](UUUSPP01_Format.md "Determines whether to copy only the binding information of the Uniface object, or the complete HTML.").  
Action on Layout Element |  Any |  X |  X |  Available only when binding an element selected in the Server Page Layout Editor. For more information, see [Action on Layout Element](UUUSPP01_BindAction.md "Choose how bind the element selected in the Server Page Layout Editor to the Uniface object.").  
Layout Style |  Entity Multiple objects  |  X |  X |  For DSPs,  Format must be set to Layout in HTML Format. For more information, see Layout Style.  
Maximum Occurrences |  Entity occurrence |  |  X |  For DSPs, occurrences are handled in Proc. For more information, see [Maximum Occurrences](Maximum_Occurrences.md "Positive integer that specifies the maximum number of occurrences to be displayed.This field does not have a default value.").  
Start At |  Entity occurrence |  |  X |  For more information, see [Start At](Start_At.md "Specify the occurrence where the current entity should begin to retrieve datathe first occurrence \(default\) or the current occurrence. The default is to start at the first occurrence.").  
At Least One Occurrence |  Entity occurrence |  |  X |  For more information, see [At Least One Occurrence](At_Least_One_Occurrence.md "At least one occurrence of the current entity appears when the server page is run. Default is true.").  
Document Style |  Component |  |  X |  For more information, see [Document Style](UUUSPP01_DocumentStyle.md "Determines whether the generated HTML for a static server page allows the page to be submitted, or is for display only.").  
  
![Note icon](../images/note_icon.gif)Note: You can set the defaults for these options in the Component Editor Preferences.

## How to

  1. Select one or more objects in Select Uniface Objects. You can:

     * Click on on object in Select Uniface Objects to select it. 

     * Ctrl+Click to select multiple objects.

     * Shift+Click to select a range of objects.

     * Press Select All .

  2. Select the desired options and click OK to generate and copy the objects as HTML.

  3. In the Server Page Layout Editor (or your HTML editor of choice), paste the objects into the server page layout at the desired location.

**Related Information**  

[Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")

[Setting Development Preferences](DEFINING_YOUR_PREFERENCES.md "You can set preferences for the Uniface Development Environment using the Utilities menu.")