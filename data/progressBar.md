[📋 Table of Contents](../toc.md)

---

# Progress Bar

The progress bar widget shows the progress of a lengthy operation.

Characteristic |  Description  
---|---  
Logical Widget Name: |  ProgessBar  
Physical Widget Default Definition:  |  uprogressbar(orientation=horizontal;smooth=false;range=100)  
Standard Triggers: |  None. The widget is display-only and does not fire any triggers.  
Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

The Progress Bar widget enables the end user to monitor an operation's progress toward completion. It shows the progress of a lengthy operation by gradually filling a rectangle with color. The progress may be presented in chunks (the default) or as a solid fill. 

The default maximum value is 100, the maximum which can be assigned is 65535. For record sets smaller then 65535 records, $curocc and $hits can be used to show the progress. For record sets larger then 65535, a percentage needs to be calculated and assigned to the progress bar which then uses the default maximum setting of 100. 

To show progress in an operation, the field value (numeric) is continually incremented until the maximum (defined by the Maximum property) is reached. The amount of color displayed by the control is always a ratio of the field value to the maximum value specified by the Maximum property.

For example, if the Maximum property is set to 100, a value of 50 causes the control to display 50 percent of the chunks, as shown:

![Progress Bar showing 50% complete](../images/progressbar.png)

## Widget Properties

Table 1. Progress Bar Properties Property |  Physical Name |  Dynamic?  
---|---|---  
[Maximum Value](Maximum.md "Maximum value allowed for the widget") |  Maximum |  Yes  
[Orientation](Orientation.md "Orientation of the the widgetvertical or horizontal.") |  Orientation |  No  
Smooth |  Smooth |  No  
[PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  PopupRect |  Yes   
  
In a form, paint a Progress Bar named PB, and a Command Button. In the Detail trigger of the Command Button, put the following Proc:

    $fieldproperties(PB) = "Maximum =100"
    $1=0
    while ($1 < 100)
       PB=$1
       $1=$1+1
       sleep(10)
       show
    endwhile

Click the command button to view the progress shown in the Progress Bar.