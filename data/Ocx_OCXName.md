[📋 Table of Contents](../toc.md)

---

# OCX Name

Name (ProgID) of the OCX control to use as a widget

Attribute | Value  
---|---  
Physical Property Name| Ocx  
Property Type| string  
Dynamic?| No  
Default value|   
  
## Description

Enter or select an OCX control from the list of registered controls. The name displayed is the ProgId of the OCX control. 

There are many OCX controls available from third parties or the public domain. Refer to your OCXs documentation for information on the properties, events and methods the OCX supports. 

You can define the logical name of the widget in the .ini file. In this case, it is recommended that you use a separate logical name for each OCX control to use. Do not start the name with the letter 'U', because this is reserved for Uniface standard widgets. 

For example, you can add the following to the [WIDGETS] section of your .ini file:

    MediaPlayer=uocxcontainer(OCX=MediaPlayer.MediaPlayer.1)

## Applies To

[OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")