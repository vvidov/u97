[📋 Table of Contents](../toc.md)

---

# Deformat

Used for temporarily converting the format of data in a field from an external format into an internal format and making that reformatted data available for processing purposes. 

Characteristic | Description  
---|---  
Trigger abbreviation| DFMT  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than zero, the data is not transferred from $format to the field and the user cannot leave the field; no further triggers are activated.   
  
## Trigger Activation

The Deformat trigger is activated in the following circumstances: 

  * When the user tries to leave the field, before any syntax checks for the field and before the Leave Field trigger. 

  * Whenever the field is referenced in Proc code. 

  * When a ^DETAIL, ^HELP, or ^MENU structure editor function is used, before the corresponding Detail, Help, or <Menu> trigger. 

In all cases, the Format trigger is activated after the Deformat trigger to restore the value of $format. 

## Description

The Deformat trigger is used to convert external data (in a component field) into the internal data format used by Uniface. The Format trigger should redo the deformatting done by Deformat. 

The Format and Deformat triggers are especially useful with custom widgets. For widgets, ValRep mapping happens after Format and before Deformat. 

When Deformat is activated, $format contains the formatted data. You can use 3GL or Proc code to convert this data. When the trigger completes, $format should contain the data ready for storage; this must be in the required syntax as defined in the syntax definition to avoid an error situation. Any subsequent operations performed on the data by Uniface will be on the internal format data in $format. 

This trigger is the only trigger that allows the developer to access the raw external data entered by the user. In any other trigger, references to the field refer to the internal format data. 

![Caution icon](../images/caution_icon.jpg)Caution:

The Deformat trigger should only be used for deformatting of the associated field. Do not use this trigger for deformatting other fields or for other field-related processing 

**Related Information**  

Format