[📋 Table of Contents](../toc.md)

---

# configManager.putProp

Sets a property to a specified value, but only if it has not been set yet. However, it is not possible to set a property that has already been set.

  * General method: 

void putProp (String PropertyName, String PropertyValue)

  * Specialized method: 

void putProp (String ComponentName, String PropertyName, String PropertyValue)

## Parameters

  * PropertyNameproperty name consisting of a series of period-separated identifiers. For example, uniface.component.average.name

  * PropertyValuevalue to give to the property

  * ComponentNamecomponent name for the property to be set. If ComponentName is null or asterisk (*), the property is set for all component names.

## Return Values

None.

## Description

putProp is a static method for class configManager. 

The following line of Java code shows the use of the putprop method with the commandline property. It assigns that subset to all subsets: 

    ConfigManager.putProp (null, "commandline", 
    "/ini=c:/uniface/adm/usys.ini" + "/asn=c:/uniface/adm/usys.asn");