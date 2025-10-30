[📋 Table of Contents](../toc.md)

---

# Format

Activated before displaying or printing the field, and after Deformat. 

Characteristic | Description  
---|---  
Trigger abbreviation| FMT  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Format trigger is activated when the field needs to be displayed or printed. In addition, the Format trigger is activated after the Deformat trigger to restore the value of $format. 

## Description

The Format and Deformat triggers are especially useful with custom widgets. Any ValRep mapping for widgets happens after Format and before Deformat. 

The Format trigger is used to convert data from the internal format used by Uniface to an external (displayed or printed) format. It is activated whenever Uniface needs to display the field. The trigger is activated when the form is initially displayed and each time an occurrence becomes active. In addition, it is activated after the Leave Field trigger, to reformat data for display after the external representation has been deformatted to create the internal format. (See the Deformat trigger.) 

![Note icon](../images/note_icon.gif)Note:  The Deformat trigger should undo the formatting done here. 

When the trigger is activated, the function $format contains the data. This data has been formatted according to the display (DIS) property of the field's layout definition. You may use Proc or 3GL code to modify the data in $format before it is displayed. When the trigger completes, $format should contain the data formatted for display. 

![Caution icon](../images/caution_icon.jpg)Caution:

_The Format trigger should be used only for formatting of the associated field. Do not use this trigger for formatting other fields or for other field-related processing._

While a screen is being filled, a field's Format trigger may be activated in several occurrences. During this activity, the occurrence that is current in the form remains unchanged. This means that if you reference another field from the Format trigger, you always reference that field in the current occurrence, which is not necessarily the same occurrence as the field whose Format trigger is being activated. 

**Related Information**  

[Deformat](Deformat.md "Used for temporarily converting the format of data in a field from an external format into an internal format and making that reformatted data available for processing purposes.")